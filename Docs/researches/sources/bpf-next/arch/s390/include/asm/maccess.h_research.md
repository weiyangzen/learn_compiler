# Research: sources/bpf-next/arch/s390/include/asm/maccess.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/maccess.h`
Declaration header for copying from real memory / crash memory. Exposes `memcpy_real_iter()`, `memcpy_real()`, `copy_oldmem_kernel()` under crash dump, and globals describing a temporary real-memory mapping area. Integration is with crash dump and low-level MM; no inline algorithm is shown here.
