# Research: sources/binutils-gdb/gdb/break-catch-syscall.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/break-catch-syscall.c`
- Purpose: implements `catch syscall` with filtering by syscall name, number, or group, and per-inferior aggregation of requested catches.
- Important symbols: `struct syscall_catchpoint`; `catch_syscall_inferior_data` registry payload with `any_syscall_count`, per-syscall counts, and total count; `target_set_syscall_catchpoint`; `catch_syscall_split_args`; completion logic for syscall names and `group:` prefixes.
- Dependencies: breakpoint framework, inferior registry, XML syscall metadata (`xml-syscall.h`), target waitstatus, and CLI helpers.
- Integration role: architecture-aware syscall catchpoint layer that can either catch all syscalls or push precise filters to capable targets.
- Risks: support is gated by `gdbarch_get_syscall_number_p`; metadata lookup depends on loaded syscall XML/groups; count cleanup relies on the inferior-exit observer.
- Study notes: this file is a good example of per-inferior breakpoint aggregation, unlike the signal catchpoint’s file-global counting.
