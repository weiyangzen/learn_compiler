# Research: sources/bcc/tools/statsnoop.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/statsnoop.py`
- Purpose: traces multiple `stat`-family syscalls and prints pathname, return/error, and optional syscall name/timestamp.
- Important symbols: enum `sys_type`, entry cache `infotmp` keyed by TID with `val_t{fname,type}`, return event `data_t`; `try_attach_syscall_probes()` conditionally attaches per actual syscall symbol.
- Dependencies/config: BCC syscall symbol resolution, Python-side failed-only and sysname formatting.
- Integration role: broadens older single-syscall tracing to multiple stat variants while staying architecture-tolerant by probing only existing entrypoints.
- Risks/study notes: pathname is copied on return from the saved user pointer, so very short-lived invalid pointers or mutation between entry/exit could affect output; return column label still says `FD` even though stat syscalls return status, not descriptors.
