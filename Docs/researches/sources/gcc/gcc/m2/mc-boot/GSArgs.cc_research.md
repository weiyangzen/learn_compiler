# Research: sources/gcc/gcc/m2/mc-boot/GSArgs.cc

## Purpose
`GSArgs.cc` gives Modula-2 code a dynamic-string view of the process command line by wrapping the lower-level Unix argument runtime.

## Important APIs/Data Structures
It exports `SArgs_GetArg` and `SArgs_Narg`. The only local types are helper aliases for `char *` and `char **` used to index the raw argv array.

## Control Flow
`SArgs_Narg` simply forwards `UnixArgs_GetArgC()`. `SArgs_GetArg` checks whether the requested index is below that count, computes the corresponding `argv[n]` pointer using manual pointer arithmetic on `UnixArgs_GetArgV()`, and returns a freshly initialized `DynamicStrings_String`. On out-of-range access it stores `NULL` and returns `false`.

## Dependencies
This file depends on `GSYSTEM`, `GUnixArgs`, and `GDynamicStrings`.

## Integration Points
Any command-line aware Modula-2 library can use this layer instead of manipulating raw `argv`. It converts process arguments into heap-managed dynamic strings, which fits the rest of the generated runtime better.

## Risks
The code assumes `UnixArgs_GetArgV()` is a standard contiguous `char **` array and that `unsigned int n` can be safely cast to `int`. Ownership of the returned dynamic string is delegated to the caller. There is no normalization for non-UTF8 or embedded-nul data.

## Test/Build Signals
Init/fini hooks are empty. Good validation targets are boundary indices, zero-argument processes, and lifetime behavior of the created dynamic strings.
