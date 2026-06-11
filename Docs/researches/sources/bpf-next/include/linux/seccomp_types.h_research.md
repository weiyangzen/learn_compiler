# Research: sources/bpf-next/include/linux/seccomp_types.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/seccomp_types.h`
- Purpose: minimal type header defining the per-task seccomp state container independent of the higher-level API header.
- Important symbols/configuration: under `CONFIG_SECCOMP`, `struct seccomp` contains `mode`, `filter_count`, and locklessly accessed `filter`; otherwise both `struct seccomp` and `struct seccomp_filter` collapse to empty placeholders.
- Dependencies/integration/risk/study notes: integration point is task credential/syscall-entry state; the comment explicitly documents that `filter` is only safe from current-task context without read locking. Risks are lockless access assumptions and config-dependent empty types, which affect embedding layout. Study this before `seccomp.h` if you need task-state shape.
