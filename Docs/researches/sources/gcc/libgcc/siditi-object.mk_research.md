# Research: sources/gcc/libgcc/siditi-object.mk

## Purpose
Defines a makefile fragment that repeatedly compiles `libgcc2.c` into many specialized helper objects, each selected by a `-DL<label>` macro and a configured `LIBGCC2_UNITS_PER_WORD` width.

## Important APIs/data structures
- Iteration variables: `iter-items`, `iter-labels`, `iter-sizes`.
- Per-item metadata variables: `$o-label`, `$o-size`.
- Pattern rules producing `$o$(objext)` and optional `$(o)_s$(objext)`.

## Control flow
On each inclusion the fragment shifts one item, one label, and one size from the corresponding lists. It then compiles `$(srcdir)/libgcc2.c` with `-DL$($*-label)` to select the appropriate `L_*` implementation inside `libgcc2.c`, and with `-DLIBGCC2_UNITS_PER_WORD=$($*-size)` to specialize the word model. Shared variants are emitted only when `enable_shared=yes`.

## Dependencies
- GNU make list functions and pattern rules.
- `gcc_compile` / `gcc_s_compile` variables from the surrounding build.
- `libgcc2.c`'s internal macro-dispatch architecture.

## Integration points
- Core build glue for turning one large source file into many discrete `libgcc` helper objects.
- Couples directly to symbol-selection macros documented in `libgcc2.c`/`libgcc2.h`.

## Risks
- The three iteration lists must stay perfectly aligned.
- Wrong label/size pairing would silently produce the wrong helper object.
- Shared and non-shared builds must remain behaviorally equivalent aside from visibility/relocation details.

## Test/build signals
- Build signal is successful repeated compilation of `libgcc2.c` into the expected helper objects.
- Link/runtime confidence comes from compiler-emitted helper calls resolving to the correct object implementations.
