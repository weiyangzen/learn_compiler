# Research: sources/flex/lib/malloc.c

## Purpose
This file provides a replacement `malloc` wrapper for platforms or configurations where Autoconf decides the system allocator’s zero-size behavior needs normalization. It guarantees a nonzero allocation request.

## Important APIs/data structures
- Exported function `rpl_malloc(size_t n)`.
- Uses `#undef malloc` to avoid macro replacement recursion from configuration headers.

## Control flow
- If `n == 0`, rewrites the request to `1`.
- Delegates to the system `malloc`.

## Dependencies
- Depends on `config.h` selecting this replacement through Autoconf machinery.
- Uses `size_t` via system headers.

## Integration points
- Included by build rules such as cross-bootstrap paths in `src/Makefile.am` when replacement allocators are needed.
- Part of the standard gnulib/Autoconf portability layer.

## Risks
- Minimal logic, but semantic differences around zero-size allocation can still surprise callers expecting `malloc(0)`-specific behavior.

## Test/build signals
- Its existence indicates the project treats allocator portability as part of the supported build matrix.
