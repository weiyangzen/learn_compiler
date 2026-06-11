# Research: sources/bpf-next/lib/raid/xor/sparc/xor_arch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/sparc/xor_arch.h`
- SPARC init policy splits by 32-bit vs 64-bit build: SPARC64 force-selects VIS or Niagara based on chip type, SPARC32 benchmarks generic plus `SPARC`.
- Important configuration comes from `__sparc__`, `__arch64__`, `tlb_type`, and `sun4v_chip_type`. Study note: this is one of the few arch headers with separate compile-time platform branches.
