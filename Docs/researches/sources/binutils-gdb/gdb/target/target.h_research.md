# Research: sources/binutils-gdb/gdb/target/target.h

Source group: `group-000366-61aa37a4be86`
Grouped report: `Docs/researches/groups/group-000366-61aa37a4be86_research.md`

## `sources/binutils-gdb/gdb/target/target.h`
- Purpose: lighter-weight shared target utility declarations, separate from the main `gdb/target.h` backend interface.
- Important symbols/configuration:
  - `gdb_thread_option` / `gdb_thread_options`.
  - Common memory/process APIs expected from the client layer: `target_read_memory`, `target_write_memory`, `target_wait`, `target_continue`, `target_stop_and_wait`, `target_mourn_inferior`.
  - String-reading helpers: `target_read_string`.
  - Terminal ownership API: `target_terminal` and `target_terminal_state`.
- Dependencies: `target/waitstatus.h`, `target/wait.h`, enum-flags utilities.
- Integration role: exposes portable helper interfaces used by common/nat/target code without pulling in the full `target_ops` definition.
- Risks:
  - This is described as a “stopgap until more code is shared”, so layering may be transitional and somewhat uneven.
  - `target_terminal` is global/static-state driven; misuse across UIs or nested operations can cause subtle terminal state bugs.
- Study notes:
  - Distinguish this header from `gdb/target.h`: this one is about common utilities and process/memory hooks, not backend vtable definition.
  - The `target_terminal::scoped_restore_terminal_state` helper is a useful pattern for temporary terminal transitions.
