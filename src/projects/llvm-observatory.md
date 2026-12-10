# LLVM Observatory

<https://arco-compilers.github.io/llvm-observatory>

## Observe What InstCombine Does and Why --- In Your Browser

![LLVM Observatory](llvm-observatory/llvm-observatory.png)

[LLVM's InstCombine](https://llvm.org/doxygen/classllvm_1_1InstCombiner.html) is the workhorse peephole pass.
It rewrites IR thousands of times per compile.
When one of those rewrites surprises you, finding out which rule fired, why, and on what value usually means a local LLVM build, printf debugging, and a lot of patience.

> Recommended Reading:
> - [How to Contribute to LLVM --- Nikita Popov](https://developers.redhat.com/articles/2022/12/20/how-contribute-llvm)
> - [How a Single Iteration of InstCombine Improves LLVM Compile Time --- Nikita Popov](https://developers.redhat.com/articles/2023/12/07/how-single-iteration-instcombine-improves-llvm-compile-time)

LLVM Observatory is a browser-based inspector for LLVM's InstCombine and AggressiveInstCombine passes.
It skips all of that.

Paste IR, hit **Run**, and see what the passes did to it ---
value by value, visit by visit, iteration by iteration.

## What you get

- **Values and replacements** --- every value the passes make, and every replacement they apply, each with the call stack that led to it.
- **Pattern matches** --- each pattern check the pass runs, and whether it matched. The source view underlines the checks that ran. Hover one to see what it matched.
- **Conditions** --- whether each branch in the pass went true or false, shown as badges over the source. Widen the view from one **visit** to a whole **iteration** or the **whole run**.
- **Optimized IR** --- the code after any iteration; the final result by default.

The trace comes in three views: a **structured** view with filters and links between values and replacements, a **json** view, and a raw **events** view.
Click a rule or a stack frame to open its source, with the conditions of that visit.
Ctrl/⌘+click a call to jump to where it's defined.
The **coverage** button lists the sources a visit or iteration touched.

## Why it's useful

- **No build.** <br>
    It all runs in the browser. There is no backend and nothing to install.
- **Real stacks, real sources.** <br>
    You see the actual rule that fired and the source it lives in, not just some leaf helper.
- **Pick your LLVM.** <br>
    The web app runs one LLVM build, and shows which one. The command line tool can observe any release from LLVM 8 on.
- **Shareable.** <br>
    **Share** copies a link that holds your IR, so a reproducer can go straight into a bug report.

## Who it's for

- Compiler engineers writing or reviewing InstCombine patches.
- LLVM contributors triaging "this rewrite looks wrong" bug reports without having to build anything.
- Anyone learning how InstCombine works --- watching the fixed-point loop unfold on a small example is the fastest way to build intuition.

## Examples

> [!TIP]
> Try a tiny IR snippet first (a couple of adds with a 0 operand will do), switch to the structured view, and watch the rules fire.

[Example 1](https://arco-compilers.github.io/llvm-observatory/?irz=AduqsFzBIU1juYJqhaZCNdeyxO5DCiBOjwHX4uUKqolctVwA)

```llvm
define i32 @f(i32 %x) {
  %a = add i32 %x, 0
  ret i32 %a
}
```

[Example 2](https://arco-compilers.github.io/llvm-observatory/?irz=AQFWAKn_OyBubyByZXdyaXRlIGluIExMVk0gMjEgzCBlYXJsaWVyCrUgqSBAc3JjKKogJXgpIHsKpsqLyiCqIDSMJXgKpr2LvSCqICXKIHRvIKkKo6kgJb0KfQo)

```llvm
; no rewrite in LLVM 21 and earlier
define i1 @src(i8 %x) {
  %lshr = lshr i8 4, %x
  %trunc = trunc i8 %lshr to i1
  ret i1 %trunc
}
```

[Example 3](https://arco-compilers.github.io/llvm-observatory/?irz=AVXMMUrEQBSH8X5O8QcJJE2YTQIWyrIHWFvbZUje6oPJG3mZZGXFRsvsAeyFzAm8gLWHshAClh_8-G4gAUon5UhgwX5_f4dqgx-QU8-k5gvq5IHyBHu5LpCwG7TNEzJbwIfW-cMo4nrqDq7rFFcWL2apZpaBNJKnniTitsEz0hZPgYcgb5l9t2ap5-FxPB49TdTGoCvKqst_v-aZNLBwZOf5TGqWZv5I2Hk_9eXfpFTqxpbK73JquK7y9VkX5jMha8yr-QU)

```llvm
; no rewrite in LLVM 21 and earlier
define range(i32 0, 7) i32 @src(i32 %0) local_unnamed_addr #0 {
  %2 = insertelement <4 x i32> poison, i32 %0, i64 0
  %3 = shufflevector <4 x i32> %2, <4 x i32> poison, <4 x i32> zeroinitializer
  %4 = tail call i32 @llvm.vector.reduce.add.v4i32(<4 x i32> %3)
  ret i32 %4
}
```

## Open Source

<https://github.com/arco-compilers/llvm-observatory>

There's also a command line tool for running the same observation outside the browser.
Contributions welcome!
