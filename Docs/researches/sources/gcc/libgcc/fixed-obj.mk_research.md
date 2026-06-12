# Research: sources/gcc/libgcc/fixed-obj.mk

## Purpose
`fixed-obj.mk` is a makefile fragment that iterates over generated fixed-point helper names and compiles `fixed-bit.c` into one object per helper symbol. It is the build-time dispatcher that turns the macro engine into concrete libgcc objects.

## Important APIs/data structures
- Iteration variables: `iter-items`, `iter-labels`, `iter-from`, `iter-to`, and the current item `o`.
- Per-object metadata variables: `$o-label`, `$o-from`, `$o-to`, and `$o-opt`.
- Recipes build normal and shared objects from `$(srcdir)/fixed-bit.c`.

## Control flow
- Each inclusion peels the first element from the iteration lists and assigns it to `o`.
- If source and destination modes are identical, it sets `$o-opt` to `-D<MODE>_MODE`; otherwise it sets conversion selectors `-DFROM_<src> -DTO_<dst>`.
- Unless the helper is excluded via `LIB2FUNCS_EXCLUDE`, it emits a compile rule for the static object and optionally one for the shared-object variant.

## Dependencies
- Consumed by `libgcc/Makefile.in` with pre-populated iteration lists.
- Depends on make variables like `gcc_compile`, `gcc_s_compile`, `objext`, `vis_hide`, `enable_shared`, and `srcdir`.
- Requires `fixed-bit.c` and the macro conventions from `fixed-bit.h`.

## Integration points
- Works together with `gen-fixed.sh`, which generates the ordered label/from/to lists consumed here.
- Controls how libgcc ends up with hundreds of tiny fixed-point helper objects instead of a monolithic runtime object.

## Risks
- The fragment assumes the iteration lists stay aligned; if one list is generated differently from the others, object names and compile flags diverge silently.
- Because it is included repeatedly, subtle variable-scope or whitespace mistakes can cascade across many targets.
- Exclusion handling can accidentally drop required helper symbols if `LIB2FUNCS_EXCLUDE` is wrong.

## Test/build signals
- Successful builds produce one object per requested helper and, when enabled, matching `_s` shared objects.
- Good validation signals are expected object-file counts and symbol presence in the built archive/shared runtime.
- Build breakage usually appears as missing libgcc helper symbols or malformed compile commands.
