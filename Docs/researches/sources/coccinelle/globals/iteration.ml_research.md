# Research: sources/coccinelle/globals/iteration.ml

## Purpose
This module tracks iteration state across multi-pass semantic patch execution, including pending file instances, virtual rule state, and initialization context.

## Important APIs/Data Structures
- `init_info` stores `(language, rule name)` plus virtual rule/env context.
- `initialization_stack`, `base_file_list`, `parsed_virtual_rules`, `parsed_virtual_identifiers`.
- `pending_info = files * virtual_rules * virtual_identifiers`.
- `pending_instances_file` and `pending_instances_dir` queues.
- `reset`, `add_pending_instance`, `get_pending_instance`, `clear_pending_instance`.

## Control Flow
`add_pending_instance` optionally extends virtual identifiers with previously defined ones, then enqueues either a directory-level pending instance or a file-level pending instance. File-specific instances are inserted so repeated requests for the same file preserve prior queue entries. `get_pending_instance` reports queue sizes when non-empty and always prefers file-specific pending instances over directory-wide ones.

## Dependencies
It depends on `Flag.defined_virtual_env` and `Common.pr2` for state extension and diagnostics.

## Integration Points
`enter.ml` stores `Iteration.base_file_list`, queries `get_pending_instance` after `Cocci.post_engine`, and loops when another iteration instance is available. This file is therefore the small state machine behind Coccinelle’s iterative rule processing.

## Risks
All state is global and queue-based, so correctness depends on disciplined reset and single-process semantics. The logic for merging virtual identifiers when `extend_vids` is true can produce subtle precedence effects if multiple iterations redefine the same names.

## Test/Build Signals
The best signal is successful iterative rule execution in the main driver. The exposed `reset` and `clear_pending_instance` functions suggest testing needs deterministic cleanup between runs.
