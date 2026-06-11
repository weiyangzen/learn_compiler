# Research: sources/binutils-gdb/gdb/nat/glibc_thread_db.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/glibc_thread_db.h`
- Purpose: bundled fallback declaration set for glibc/NPTL thread debugging when system `thread_db.h` is unavailable.
- Important symbols/configuration: full `td_err_e`, thread/event enums, event-set macros, opaque handle types, `td_thrinfo_t`, `td_notify_t`, `td_event_msg_t`, and prototypes for the libthread_db API.
- Dependencies/integration: depends on pthread, procfs, signal, and libc types; `gdb_thread_db.h` includes it as a compatibility substitute.
- Risks/study notes: this is effectively an ABI mirror of libthread_db. Type sizes, enum values, and struct layout must match the external library; otherwise dynamic calls succeed but decode data incorrectly.
