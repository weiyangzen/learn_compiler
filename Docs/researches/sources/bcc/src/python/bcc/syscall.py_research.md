# Research: sources/bcc/src/python/bcc/syscall.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/syscall.py`
- Purpose: syscall-number to syscall-name lookup utility with runtime override from `ausyscall`.
- Important symbols/configuration: large hardcoded `syscalls` dict for x86_64, including modern entries through numbers in the 460s; `_parse_syscall()` decodes `ausyscall --dump` output; `syscall_name()` returns bytes and falls back to `[unknown: N]`.
- Dependencies: `subprocess` and `platform`.
- Integration role: helper for tracing/reporting tools that need human-readable syscall names without consulting kernel headers at runtime.
- Risks: hardcoded table is architecture-specific and explicitly not guaranteed current; on non-`x86_64`, missing `ausyscall` raises immediately; parsed `ausyscall` values replace the whole dict at import time, so import behavior depends on host tooling availability.
- Study notes: the file documents the source kernel table URL and generation awk; returned names are bytes, consistent with BCC’s broader bytes-first API.
