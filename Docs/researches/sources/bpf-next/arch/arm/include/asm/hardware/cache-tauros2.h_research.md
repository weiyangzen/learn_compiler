# Research: sources/bpf-next/arch/arm/include/asm/hardware/cache-tauros2.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hardware/cache-tauros2.h`
Purpose: simple feature flags and init prototype for Marvell Tauros2 cache. Key symbols are prefetch/linefill feature bits and `tauros2_init()`. Integration role is platform L2 cache setup. Risk/study: minimal surface here; semantics of `features` depend on implementation elsewhere.
