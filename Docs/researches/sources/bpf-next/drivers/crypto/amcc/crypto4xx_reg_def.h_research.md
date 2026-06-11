# Research: sources/bpf-next/drivers/crypto/amcc/crypto4xx_reg_def.h

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amcc/crypto4xx_reg_def.h`
Purpose: low-level register map and DMA descriptor ABI for the PPC4xx engine. Important symbols: register offsets for CE, PRNG, interrupt, ring, and DMA control blocks; packed unions such as `ce_pe_dma_cfg`, `ce_ring_size`, `ce_pd_ctl`, and descriptor structs `ce_gd`, `ce_sd`, `ce_pd`; constants for thresholds, interrupt bits, ring sizes, and device control flags. Dependencies/integration: `crypto4xx_core.c` uses these definitions directly for MMIO programming and ring memory layout, so they are effectively hardware ABI. Risks/study notes: packed C bitfields are compiler- and endianness-sensitive, which is always worth checking when debugging cross-toolchain issues; the comments suggest some values are ad hoc tuning constants rather than architecturally guaranteed numbers.
