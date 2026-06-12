# Research: sources/gcc/gcc/m2/gm2-compiler/DynamicPath.def

## Purpose
This module defines an opaque path-list abstraction for search paths built from dynamic strings. It exists to collect, combine, and search path elements without exposing representation details.

## Important APIs/Data Structures
`PathList` is the only public data type and is intentionally opaque. The API supports creation (`InitPathList`), destruction (`KillPathList`), append-like growth (`Cons`), concatenation (`ConsList`), ownership transfer (`Stash`), lookup (`FindFileName`), and debugging (`DumpPath`).

## Control Flow
Typical use is to build a list from an initial path string, extend it with additional directories, and then query it with `FindFileName`. `Stash` is a notable control-flow helper because it both returns the current list and clears the caller's variable, which suggests explicit ownership handoff.

## Dependencies
The only imported dependency is `DynamicStrings.String`, so all path elements and filenames are represented using that string abstraction.

## Integration Points
This module is a natural dependency for source-file discovery, module search paths, and environment-derived path defaults. Its opaque handle makes it suitable as a utility layer reused by higher compiler services without exposing list internals.

## Risks
Because `PathList` is opaque, callers must infer ownership from procedure names and comments. `Cons` is described as appending despite its conventional list-oriented name, which is easy to misread. `FindFileName` also returns `NIL` on failure, so callers need null-aware string handling.

## Test/Build Signals
Good signals are correct concatenation order, predictable destruction semantics after `KillPathList` and `Stash`, and successful file resolution across multi-entry search paths. Interface-level build failures would show up as string-type or handle-type mismatches.
