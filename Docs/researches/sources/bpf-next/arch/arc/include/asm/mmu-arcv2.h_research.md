# Research: sources/bpf-next/arch/arc/include/asm/mmu-arcv2.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/mmu-arcv2.h`
MMUv3/MMUv4 register numbers, PID/TLB command constants, PTE bit masks used in PD0/PD1, and helpers to program ASID and cached PGD pointer. Integration role is the low-level MMU interface used by TLB/MM/context code. Risk: header name says “arcv2” but it covers MMUv3 too; PAE40 enablement and command differences are config-sensitive.
