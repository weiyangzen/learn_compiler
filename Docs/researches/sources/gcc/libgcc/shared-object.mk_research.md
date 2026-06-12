# Research: sources/gcc/libgcc/shared-object.mk

## Purpose
Provides a reusable makefile fragment for compiling a sequence of source items into normal and shared-library-flavored `libgcc` objects, including symbol-hiding support for assembler sources.

## Important APIs/data structures
- Iteration variables: `iter-items`, current item `o`, derived `base`.
- Per-file flags: `c_flags-$o`, `as_flags-$o`.
- Build recipes for `$(base)$(objext)` and `$(base)_s$(objext)`.
- Helper variables/macros expected from the including makefile: `gcc_compile`, `gcc_s_compile`, `vis_hide`, `gen-hide-list`.

## Control flow
Each inclusion consumes the first path from `iter-items`, derives its basename, and dispatches on suffix. `.c` files compile directly into normal and shared variants. `.S` and `.asm` files compile through an additional `.vis` generation step so the non-shared object can include a generated visibility-hiding list. Unsupported suffixes trigger a make error.

## Dependencies
- GNU make functions like `firstword`, `filter-out`, `basename`, `suffix`.
- Build-system variables supplied by higher-level `libgcc` makefiles.

## Integration points
- Included repeatedly from larger make rules to avoid duplicating object recipes.
- Cooperates with visibility-generation machinery for shared-library symbol control.

## Risks
- Assumes basename uniqueness is sufficient for generated targets.
- Incorrect `iter-items` ordering or missing helper variables will produce confusing make failures.

## Test/build signals
- Build signal is successful object generation for both C and assembler sources in shared and non-shared modes.
- A failing `$(error Unsupported file type: ...)` is an intended guardrail for unexpected inputs.
