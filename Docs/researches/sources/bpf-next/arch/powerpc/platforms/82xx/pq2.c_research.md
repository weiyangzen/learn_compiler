# Research: sources/bpf-next/arch/powerpc/platforms/82xx/pq2.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/82xx/pq2.c`
Purpose: tiny common PowerQUICC II support file containing only restart logic in this subset. Important symbol: `pq2_restart()` sets `RMR_CSRE`, clears key MSR bits to force checkstop, and panics if reset fails; it is marked `NOKPROBE_SYMBOL`. Dependencies are CPM2 IMMR mapping and low-level MSR manipulation. Integration role: shared restart hook used by 82xx machine definitions. Study note: failure mode is explicit panic after attempting a hardware-induced restart.
