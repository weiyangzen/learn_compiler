# Research: sources/bpf-next/arch/s390/kernel/vdso/getcpu.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso/getcpu.c`
- vDSO implementation of `getcpu` for s390.
- Reads the TOD clock extended format and returns `clk.pf` as the current CPU number; NUMA node is always reported as zero here.
- Depends on the kernel having programmed the TOD programmable field via `vdso_getcpu_init()`.
- Integration role: called through the userspace wrapper symbol `__kernel_getcpu`.
- Risks/study notes: correctness depends on the programmable field being updated on CPU startup/migration paths.
