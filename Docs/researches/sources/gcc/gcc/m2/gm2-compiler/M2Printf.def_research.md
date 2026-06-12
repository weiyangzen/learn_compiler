# Research: sources/gcc/gcc/m2/gm2-compiler/M2Printf.def

## Purpose
`M2Printf` provides a compact `printf`-style formatting layer for compiler internals. It gives modules a consistent way to emit formatted output to standard output or arbitrary files without depending on a larger formatting subsystem.

## Important APIs/data structures
The interface exports `printf0` through `printf4` and `fprintf0` through `fprintf4`, with arity-based overloads rather than variadics. Arguments are passed as `ARRAY OF BYTE`, and file-backed output uses `FIO.File`. The comment documents supported escapes and format verbs including `%a`, `%d`, `%c`, and `%s`.

## Control flow
Callers choose the overload matching their argument count and whether the destination is stdout or an explicit file handle. The formatter translates escapes and substitution directives before emission, which makes it a one-shot "format and write" service rather than a reusable builder object.

## Dependencies
The definition imports `SYSTEM.BYTE` and `FIO.File`. The comment also notes an implementation dependency on `NameKey` for `%a` translation, even though that dependency is hidden from the public signature.

## Integration points
This module is a utility likely used by debug printers, quiet/non-quiet wrappers, dump code, and possibly legacy output paths. `fprintf*` makes it suitable for report or generated-file emission, not just console logs.

## Risks
The fixed-arity interface is simple but easy to mismatch with the format string. Passing raw `BYTE` arrays also weakens type safety around argument interpretation.

## Test/build signals
The explicit split between stdout and file output, and the documented supported verbs, give clear test targets. Build confidence comes from correct formatting of names, integers, chars, and strings across both destinations.
