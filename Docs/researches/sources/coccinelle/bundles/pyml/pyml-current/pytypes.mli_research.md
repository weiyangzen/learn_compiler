# Research: sources/coccinelle/bundles/pyml/pyml-current/pytypes.mli

## Purpose
`pytypes.mli` publishes the stable signature for the small shared types used across the PyML OCaml code.

## Important APIs/Data Structures
- Abstract `type pyobject`.
- Sum types `compare`, `input`, and `'a file`.
- Signatures for `int_of_compare`, `compare_of_int`, `input_of_int`, and `file_map`.

## Control Flow
- No executable logic; it serves as a compile-time contract.
- The abstraction of `pyobject` prevents consumers from depending on its representation.

## Dependencies
- Depends on the matching implementation in `pytypes.ml`.

## Integration Points
- Other PyML modules compile against this interface to share comparison/input modes and path-or-channel file values consistently.

## Risks
- Very low runtime risk, but interface drift would break compilation for downstream modules.

## Test/Build Signals
- Signature checking itself is a build signal that the implementation still matches the intended API.
