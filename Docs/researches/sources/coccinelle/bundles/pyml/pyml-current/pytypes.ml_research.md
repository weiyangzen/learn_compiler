# Research: sources/coccinelle/bundles/pyml/pyml-current/pytypes.ml

## Purpose
`pytypes.ml` defines small shared OCaml types and conversion helpers used by the PyML OCaml layer. It centralizes enums and wrappers that mirror values coming from the Python C API.

## Important APIs/Data Structures
- Abstract `type pyobject`: placeholder type for Python-backed values on the OCaml side.
- `type compare = LT | LE | EQ | NE | GT | GE`: mirrors Python rich-comparison opcodes.
- `type input = Single | File | Eval`: mirrors Python parser/input mode constants.
- Conversion helpers:
  `int_of_compare`, `compare_of_int`, `input_of_int`.
- File abstraction:
  `type 'a file = Filename of string | Channel of 'a`
  and `file_map`.

## Control Flow
- The file is purely functional and declarative.
- Each conversion function performs a fixed pattern match between OCaml constructors and integer encodings.
- Unknown integers raise `Failure`, making invalid upstream C or wrapper data a hard error.
- `file_map` transforms the channel payload while preserving the `Filename` variant unchanged.

## Dependencies
- Only the OCaml standard library.

## Integration Points
- `compare` and `input` are natural companions to wrapper functions in the C stubs that expect Python comparison opcodes and parser modes.
- The polymorphic `'a file` abstraction is used by file-loading helpers that accept either a filesystem path or an already-open channel.

## Risks
- Integer mappings are implicit ABI contracts; if upstream Python constants changed, these helpers would silently become wrong until exercised.
- The exception on unknown integers gives clear failure but no recovery path.

## Test/Build Signals
- The mappings are exercised indirectly by higher-level PyML operations and tests such as file loading and comparison-related runtime paths.
