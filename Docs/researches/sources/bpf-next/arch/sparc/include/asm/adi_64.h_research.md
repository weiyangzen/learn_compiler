# Research: sources/bpf-next/arch/sparc/include/asm/adi_64.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/adi_64.h`
Purpose: declarations for SPARC64 ADI capability/config state. Important symbols: `struct adi_caps`, `struct adi_config`, global `adi_state`, `mdesc_adi_init()`, inline accessors `adi_capable()`, `adi_blksize()`, `adi_nbits()`. Dependencies: later firmware discovery code populates `adi_state`. Integration role: ABI-facing source for ADI auxvec data and kernel feature tests. Risks/study notes: header exposes mutable global state contract; users must treat ADI as runtime-detected, not compile-time guaranteed.
