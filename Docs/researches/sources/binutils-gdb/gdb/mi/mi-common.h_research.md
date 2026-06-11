# Research: sources/binutils-gdb/gdb/mi/mi-common.h

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-common.h`
- Purpose: defines `async_reply_reason` enum used in MI async notifications.
- Important symbols/config: enumerators for breakpoint/watchpoint/exit/signal/solib/fork/syscall/exec/no-history reasons; `EXEC_ASYNC_LAST` sentinel.
- Dependencies: none in this header.
- Integration role: shared protocol enum between stop-event producers and stringification code.
- Risks: comment explicitly notes documentation sync requirement (`gdb.texinfo`) when editing.
- Study notes: stable protocol-facing enum, not just an internal convenience.
