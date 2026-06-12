# Research: sources/bison/lib/path-join.c

## Purpose
This helper implements safe path concatenation with sensible handling for empty or absolute second arguments. Its purpose is to centralize a common pathname operation behind one allocation-owning function.

## Important APIs/Data Structures
The exported API is `char *xpath_join(const char *path1, const char *path2)`. Internally it relies on gnulib helpers `xstrdup`, `xconcatenated_filename`, and the `IS_ABSOLUTE_PATH` predicate; there are no custom structs or global state.

## Control Flow
Control flow is a three-way branch: if `path2` is null or empty, duplicate `path1`; else if `path2` is absolute, duplicate `path2`; otherwise concatenate `path1` and `path2` with the gnulib filename helper and return a newly allocated string.

## Dependencies
It depends on `path-join.h`, `config.h`, and gnulib headers `concat-filename.h`, `filename.h`, and `xalloc.h`. Allocation behavior follows gnulib's `x*` convention, which aborts on failure rather than returning null.

## Integration Points
This source integrates with `path-join.h` and is added to `libbison.a` by `lib/local.mk`. Any internal code that needs predictable path joining without rewriting absolute-path checks can consume it.

## Risks
The main risk is ownership expectations: callers receive allocated memory and must treat it accordingly. Behavior around platform-specific absolute-path syntax is delegated to gnulib, so any mismatch there is outside this file but still affects results.

## Test/Build Signals
The build signal is successful compilation into the internal library and a matching declaration in `path-join.h`. There are no direct tests here, so correct behavior is inferred from library consumers.
