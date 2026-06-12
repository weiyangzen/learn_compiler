# Research: sources/gcc/gcc/m2/gm2-compiler/M2Search.def

## Purpose
`M2Search` resolves Modula-2 source files by searching configured directories and applying known source extensions. It provides the path-discovery boundary between command-line/module names and actual files on disk.

## Important APIs/data structures
The main entry points are `FindSourceFile`, `FindSourceDefFile`, and `FindSourceModFile`, all returning success plus out-parameters for the full path and the chosen name. `SetDefExtension` and `SetModExtension` customize the default `.def` and `.mod` style suffixes. All paths are carried as `DynamicStrings.String`.

## Control flow
Consumers provide either a concrete file name or a module stem, then receive either a newly allocated absolute path or `NIL` on failure. Extension setters adjust subsequent lookup behavior, so option parsing or dialect setup must run before searches that depend on non-default suffixes.

## Dependencies
The only explicit import is `DynamicStrings.String`. Hidden dependencies include search-path option state, filesystem traversal, and source naming conventions.

## Integration points
This module is used by the driver, import/module resolution, and preprocessing setup. It also connects to `M2Options` through extension and search-path configuration.

## Risks
Ownership matters: the comments say returned strings are newly assigned and some setter arguments should be deallocated by the caller. Inconsistent extension setup or search-path ordering could resolve the wrong module file.

## Test/build signals
The interface exposes three clear lookup modes and two extension controls. Useful signals include successful absolute-path resolution, correct failure behavior with `NIL`, and correct switching between default and customized source suffixes.
