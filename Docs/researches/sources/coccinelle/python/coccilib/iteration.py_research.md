# Research: sources/coccinelle/python/coccilib/iteration.py

## Purpose
Provides a Python-side helper object for registering deferred iteration requests with the Coccinelle runtime.

## Important APIs/Data Structures
Defines `PY3`, `string_types`, `string_check`, and the `Iteration` class. `Iteration` tracks optional file filters, virtual rules, virtual identifiers, and whether to extend virtual identifiers.

## Control Flow
Mutator methods validate argument types before updating private fields. `register()` sends the accumulated configuration to `Cocci().add_pending_instance(...)`, which is implemented on the OCaml side by `yes_pycocci.ml`.

## Dependencies
Imports `Cocci` from `coccinelle` and `version_info` from `sys`.

## Integration Points
Embedded Python scripts can create `Iteration` objects to request more analysis passes. The final handoff occurs through the OCaml bridge method `add_pending_instance`.

## Risks
`set_extend_virtual_ids` appears buggy: it checks the type but then calls `self.__extend_virtual_ids(value)` instead of assigning the boolean-like flag. That likely raises a runtime error once used.

## Test/Build Signals
Import and simple registration tests provide the main signal. The apparent setter bug should be caught by even a minimal unit exercise of `set_extend_virtual_ids`.
