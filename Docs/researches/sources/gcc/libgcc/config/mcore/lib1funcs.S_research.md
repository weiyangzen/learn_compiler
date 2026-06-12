# Research: sources/gcc/libgcc/config/mcore/lib1funcs.S

## Purpose
This file is MCore's assembly bundle for several libgcc integer helpers and floating-point comparison stubs. Like other target `lib1funcs` files, it emits different symbols depending on which `L_*` preprocessor selectors are enabled.

## Important APIs/Data Structures
- Macro utilities `SYM`, `TYPE`, `SIZE`, `FUNC_START`, and `FUNC_END` standardize symbol generation across ELF and non-ELF builds.
- Integer helpers include `__udiv32`/`__udivsi32`, `__urem32`/`__umodsi3`, `__div32`/`__divsi3`, and `__rem32`/`__modsi3` under `L_udivsi3`, `L_umodsi3`, `L_divsi3`, and `L_modsi3`.
- Comparison stubs under `L_eqdf2`...`L_ledf2` and `L_eqsf2`...`L_lesf2` tail-jump to `__cmpdf2` or `__cmpsf2` through `COMPARE_DF_JUMP` and `COMPARE_SF_JUMP`.

## Control Flow
- The division and remainder helpers build a 64-bit dividend from `r1:r2`, use `r4` as a sentinel-encoded quotient accumulator, skip leading zeros with `ff1`, and then run a shift/subtract loop with `lslc`, `addc`, and `cmphs`.
- Divide-by-zero is handled uniformly with `trap 3`, while zero dividends return quickly without entering the main loop.
- Signed divide and remainder wrappers normalize signs before calling the unsigned core logic and then reapply sign corrections to quotient and remainder as needed.
- The floating compare stubs intentionally do no comparison work themselves; they jump directly to the target's canonical compare helper so all ABI variants share one implementation.

## Dependencies
- The file depends on MCore instruction semantics for `ff1`, `lslc`, `addc`, `cmphs`, `trap`, and on the calling convention used by GCC for libgcc helper arguments/results.
- It also depends on build-system `L_*` selectors so only the requested symbols are emitted into a given object.

## Integration Points
- This is a central libgcc integration point for MCore integer division/remainder and soft-float compare ABI compatibility.
- The compare stubs are specifically there because GCC expects the relational helper entry points to behave like the target's canonical compare routines.

## Risks
- The source contains commented-out alternative optimization logic marked as incorrect during OS work, which is a direct warning that this algorithm has tricky edge conditions.
- Because several symbols share one body through aliases and preprocessor control, configuration-specific gaps in testing can leave one emitted variant broken while others appear healthy.

## Test/Build Signals
- Validation needs MCore divide/mod tests, divide-by-zero trap tests, and soft-float comparison ABI tests for both single and double precision entry-point names.
- Successful assembly and linking under both ELF and non-ELF configurations are the first build signals for this file.
