# Research: sources/binutils-gdb/gdbserver/gdb_proc_service.h

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/gdb_proc_service.h`
- Provides a gdbserver-local replacement `ps_prochandle` for systems lacking native `<proc_service.h>`.
- The struct is intentionally empty; comment states all context is derived from the current inferior rather than stored in the handle.
- Depends on shared declarations from `gdbsupport/gdb_proc_service.h`.
- Integration role: satisfies `libthread_db` / proc-service API signatures used by low-level thread/TLS helpers without carrying per-handle state.
- Risks/study notes: emptiness means all consumers must rely on ambient globals/current inferior, which keeps the ABI small but couples behavior to global execution context.
