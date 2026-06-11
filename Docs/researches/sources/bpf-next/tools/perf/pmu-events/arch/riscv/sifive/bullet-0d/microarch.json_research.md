# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/microarch.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/microarch.json`
Purpose: Bullet-0d interlock, blocking, replay, branch-mispredict, and flush events, plus two extra TLB-stall counters. Important symbols include all Bullet-07-style entries and the added `ITLB_MISS_STALL` and `DTLB_MISS_STALL`. Integration role is a slightly richer microarchitectural view than Bullet-07. Risks/study notes: the extra TLB stall events make this variant non-identical; readers should not assume full portability of microarch analyses across Bullet directories.
