# Research: sources/bpf-next/arch/parisc/kernel/vdso64/restart_syscall.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso64/restart_syscall.S`
- Purpose/integration: Reuses the shared restart-syscall trampoline source for the 64-bit vDSO build.
- Key symbols/deps/risks/study notes: includes the 32-bit source, which already has `__VDSO64__` conditionals for stack-width differences. The study point is that ABI differences are handled in the shared assembly rather than separate files.
