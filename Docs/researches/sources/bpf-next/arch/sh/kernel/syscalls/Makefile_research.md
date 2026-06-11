# Research: sources/bpf-next/arch/sh/kernel/syscalls/Makefile

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/syscalls/Makefile`
- Purpose: build-time generator for SH syscall headers: emits UAPI `unistd_32.h` and internal `syscall_table.h` from `syscall.tbl` using `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`.
- Integration: tooling-critical for keeping the syscall ABI list and the assembly syscall table in sync.
