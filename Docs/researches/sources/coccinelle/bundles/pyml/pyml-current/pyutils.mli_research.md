# Research: sources/coccinelle/bundles/pyml/pyml-current/pyutils.mli

## Purpose
`pyutils.mli` documents and exposes the non-Python-dependent utility layer used by PyML code and tests.

## Important APIs/Data Structures
- Declares the full utility surface from `pyutils.ml`, with inline comments explaining intended semantics for substring extraction, numeric parsing, line reading, resource cleanup, temporary files, pipes, and stdin/channel indirection.
- The signature for `with_temp_file` makes the callback shape explicit as `string -> in_channel -> 'a`.

## Control Flow
- The file has no runtime behavior.
- Its primary control function is documentation plus type-level enforcement of the resource helper contracts.

## Dependencies
- Depends on the implementation module and OCaml interface comments only.

## Integration Points
- Consumers such as `pyml_tests.ml` rely on these signatures instead of implementation details.
- The interface comments make this one of the clearer local sources for intended behavior in the PyML utility layer.

## Risks
- The signature exposes Unix-oriented helpers without platform notes in the types themselves; callers must know when to gate usage.
- Documentation says what functions should do, but cleanup and exceptional-path correctness still depend on the implementation.

## Test/Build Signals
- Interface checking is a build signal.
- The descriptive comments align with behaviors validated indirectly by the test suite.
