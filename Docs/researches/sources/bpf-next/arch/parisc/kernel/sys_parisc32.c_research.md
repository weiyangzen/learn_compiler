# Research: sources/bpf-next/arch/parisc/kernel/sys_parisc32.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/sys_parisc32.c`
- Purpose/integration: Minimal stub layer for 32-on-64 syscalls that have no implementation.
- Key symbols/deps/risks/study notes: `sys32_unimplemented()` just logs the task and syscall number from `%r20` then returns `-ENOSYS`. Integration is via the generated syscall table, so the important study point is where this stub is referenced in `syscall.tbl`.
