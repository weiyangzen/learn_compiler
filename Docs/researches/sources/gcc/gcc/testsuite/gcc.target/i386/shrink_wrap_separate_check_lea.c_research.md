# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shrink_wrap_separate_check_lea.c

## Purpose
This compile-only test checks a very specific shrink-wrap-separate code-generation rule on x86-64: stack pointer adjustment inserted between flag-setting branches must use `lea`, not `sub`, so condition flags are preserved.

## Important APIs/Data Structures
The only function is `foo(int num)`. It uses register variables pinned to `r13` and `r12` and an empty inline `asm volatile` with `"+r"` constraints to keep those callee-saved registers live.

## Control Flow
`foo` returns early when `num` is zero. Otherwise it initializes `r13`, loops from `0` to `num - 1`, creates a per-iteration `r12`, and issues the empty asm to force register usage. This shape encourages separate shrink-wrapping of saved registers. The tests then scan both the RTL dump and the assembly.

## Dependencies
It depends on `-fdump-rtl-pro_and_epilogue`, x86-64 code generation, and inline-asm register allocation behavior.

## Integration Points
The file ties together pass-level and final-assembly checks: one directive looks for wrapped components in the RTL dump, and another insists on a `lea` touching `%rsp`.

## Risks
This is highly backend-specific and sensitive to register allocation, prologue strategy, and exact dump numbering. Small backend changes can invalidate the expected wrapped component index.

## Test/Build Signals
Success requires the expected `sep 40` marker in the dump and a `lea[lq] ...(%rsp)` pattern in assembly.
