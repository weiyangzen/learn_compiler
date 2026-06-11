# Research: sources/bpf-next/arch/loongarch/mm/maccess.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/maccess.c`
- Purpose: policy hook for nofault kernel memory reads.
- Important symbols: `copy_from_kernel_nofault_allowed()` returns true when the source address has the top bit set, i.e. is in kernel address space.
- Dependencies/integration: used by generic nofault access helpers.
- Risks/study notes: extremely simple address classification; correctness depends on LoongArch canonical kernel-space layout.
