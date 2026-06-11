# Research: sources/binutils-gdb/gdb/inferior.c

Source group: `group-000321-3ad6c18155d8`
Grouped report: `Docs/researches/groups/group-000321-3ad6c18155d8_research.md`

## `sources/binutils-gdb/gdb/inferior.c`
Purpose: owns inferior object lifecycle, selection, list management, CLI for multi-inferior operations, and connection/program-space cloning/sharing behavior.

Important symbols/configuration:
- Globals: `inferior_list`, `highest_inferior_num`, `print_inferior_events`, `current_inferior_`.
- Lifecycle:
  - create: `add_inferior_silent`, `add_inferior`, `add_inferior_with_spaces`
  - reset-but-keep object: `exit_inferior`, `detach_inferior`
  - destroy: `delete_inferior`, `prune_inferiors`
- Selection/context: `current_inferior`, `set_current_inferior`, `switch_to_inferior_no_thread`, `maybe_switch_inferior`, `inferior_command`.
- Lookup/helpers: `find_inferior_id`, `find_inferior_pid`, `find_inferior_ptid`, `find_inferior_for_program_space`, `number_of_live_inferiors`.
- Target-stack management is on `inferior` methods: `push_target`, `unpush_target`, `pop_all_targets_*`, `process_target`.
- Multi-inferior commands:
  - `info inferiors`
  - `add-inferior`
  - `clone-inferior`
  - `remove-inferiors`
  - `detach inferiors`
  - `kill inferiors`
- Internal variable: `$_inferior` via `inferior_id_make_value`.

Dependencies/integration:
- Integrates with interpreters and observer notifications for add/remove/appear/disappear/clone events.
- Uses program spaces/address spaces, target connections, symbol loading (`exec_file_attach`, `symbol_file_add_main`), thread registry, and command option parsing.
- `clone_inferior_command` clones user-managed execution context: args, cwd, tty, selected environment mutations, target description, and program space.

Risks:
- Refcount semantics are nontrivial: inferiors are intrusive/refcounted, but list membership is also an implicit strong reference.
- `delete_inferior` must clear threads, notify, pop targets, and possibly delete `pspace` in the right order; wrong ordering would leak target refs or dereference invalid program-space state.
- `switch_to_inferior_and_push_target` conditionally reuses the current connection; sharing rules depend on target capabilities and user `-no-connection`.
- `clone_inferior_command` copies only user-set/unset env deltas, not a raw full environment snapshot.

Study notes:
- `initialize_inferiors` establishes the invariant that GDB always has at least one inferior.
- The distinction between `exit_inferior` and `delete_inferior` is central: exited inferiors can remain as inert objects until pruned or removed.
- `print_inferior` is the main view-model for CLI/MI inferior listing.
