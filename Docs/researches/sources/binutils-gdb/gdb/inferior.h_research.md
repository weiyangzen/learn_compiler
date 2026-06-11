# Research: sources/binutils-gdb/gdb/inferior.h

Source group: `group-000321-3ad6c18155d8`
Grouped report: `Docs/researches/groups/group-000321-3ad6c18155d8_research.md`

## `sources/binutils-gdb/gdb/inferior.h`
Purpose: primary public interface and data model for inferior state, execution control hooks, and cross-module contracts used by `infcmd.c`, `inflow.c`, target backends, and thread/frame code.

Important symbols/configuration:
- Global execution state and helpers:
  - `inferior_ptid`
  - `stop_stack_dummy`
  - `stopped_by_random_signal`
  - `print_inferior_events`
  - `prepare_execution_command`, `post_create_inferior`, `setup_inferior`, `continue_1`, `interrupt_target_1`
- Stop policy enum: `stop_kind` with `NO_STOP_QUIETLY`, `STOP_QUIETLY`, `STOP_QUIETLY_REMOTE`, `STOP_QUIETLY_NO_SIGSTOP`.
- Inferior-private target hook base: `private_inferior`.
- `inferior_control_state` currently tracks `stop_soon`.
- Core class `inferior` encapsulates:
  - target stack
  - thread list and `ptid_thread_map`
  - args/cwd/tty/env
  - program/address space, architecture, target description
  - attach/vfork/startup/setup flags
  - displaced stepping state
  - per-inferior registry
  - continuation queue for async completion
- RAII utilities:
  - `scoped_restore_current_inferior`
  - `scoped_restore_current_inferior_for_memory`
  - unique_ptr deleters for infcall suspend/control state

Dependencies/integration:
- Pulls in breakpoint, frame, target, thread, program-space, refcounting, intrusive list, registry, and iterator infrastructure.
- Defines inline global iteration helpers by including `inferior-iter.h` after the class definition.

Risks:
- This is a high-coupling header; changing field semantics affects many subsystems.
- `inferior::deletable()` is based on refcount only; callers must still respect current-selection and active-process rules.
- Several flags (`needs_setup`, `starting_up`, `in_initial_library_scan`, `pending_detach`) encode lifecycle phases that other code must honor before touching memory/registers.

Study notes:
- Read the `inferior` class comments closely: they explain why architecture and target stack are per-inferior rather than purely global or per-thread.
- The inline iteration helpers and RAII context switchers are foundational for safe inferior-aware code.
