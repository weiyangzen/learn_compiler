# Research: sources/bpf-next/arch/parisc/kernel/vdso32/vdso32_generic.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso32/vdso32_generic.c`
- Purpose/integration: C implementations of vDSO entrypoints that simply fall back to real syscalls rather than using a fast userspace time algorithm.
- Key symbols/deps/risks/study notes: `__vdso_gettimeofday()`, `__vdso_clock_gettime()`, and `__vdso_clock_gettime64()` use the `syscall2` helper and numbers from `uapi/asm/unistd_32.h`. Integration is minimal: this vDSO is more of an ABI wrapper than a performance optimization.
