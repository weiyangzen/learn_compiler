# Research: sources/coccinelle/python/pycocci_aux.mli

## Purpose
Declares the string-conversion helpers used by the Python bridge.

## Important APIs/Data Structures
Exports `exprlistrep`, `paramlistrep`, `initlistrep`, `fieldlistrep`, and `stringrep`.

## Control Flow
No executable flow exists in the interface. It establishes the conversion helpers available to Python bridge code.

## Dependencies
Depends on `Ast_c` types for arguments, parameters, initializers, fields, and binding kinds.

## Integration Points
Used primarily by `yes_pycocci.ml` during metavariable marshaling.

## Risks
The interface does not expose which binding variants receive placeholder `TODO` output versus full pretty-print support.

## Test/Build Signals
Compilation and runtime formatting checks are the key signals.
