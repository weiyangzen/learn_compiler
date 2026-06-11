# Research: sources/bpf-next/arch/parisc/kernel/vdso32/restart_syscall.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso32/restart_syscall.S`
- Purpose/integration: Tiny vDSO trampoline that reloads the saved return pointer and re-enters the gateway page with `__NR_restart_syscall`.
- Key symbols/deps/risks/study notes: `__kernel_restart_syscall` depends on stack layout and the fixed gateway entry at `0x100(%sr2,%r0)`. It is extremely small but ABI-critical because signal restart logic in `signal.c` points user return flow here.
