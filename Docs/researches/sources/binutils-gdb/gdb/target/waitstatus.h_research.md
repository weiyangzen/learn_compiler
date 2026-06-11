# Research: sources/binutils-gdb/gdb/target/waitstatus.h

Source group: `group-000366-61aa37a4be86`
Grouped report: `Docs/researches/groups/group-000366-61aa37a4be86_research.md`

## `sources/binutils-gdb/gdb/target/waitstatus.h`
- Purpose: defines the target wait-event model, including event kinds, helper predicates/stringifiers, ownership-aware `target_waitstatus`, and extended stop reasons.
- Important symbols/configuration:
  - `enum target_waitkind`: exited/stopped/signalled/load/fork/vfork/exec/syscall/spurious/ignore/history/resume/thread lifecycle events.
  - Helpers: `is_new_child_status`, `target_waitkind_str`.
  - `struct target_waitstatus`:
    - kind-tagged union payload.
    - explicit setters/getters.
    - custom copy/move/destructor logic to manage `execd_pathname`.
    - `to_string ()` declaration.
  - `enum target_stop_reason`: distinguishes SW breakpoint, HW breakpoint, watchpoint, single-step, etc.
- Dependencies: diagnostics support, `gdb/signals.h`, `ptid_t` visibility through included headers.
- Integration role: canonical event container exchanged between target backends and higher-level infrun logic.
- Risks:
  - Manual union + custom lifetime management means `EXECD` is the sensitive case; incorrect setter/copy/reset usage would leak or double-free.
  - Adding new wait kinds requires synchronized updates in `target_waitkind_str`, `to_string`, and likely many switch sites.
- Study notes:
  - This file is central for event semantics during stop/wait handling.
  - The distinction between `THREAD_CLONED`, `THREAD_CREATED`, and process fork/vfork is explicit and matters for when GDB should add objects to its thread/inferior lists.
