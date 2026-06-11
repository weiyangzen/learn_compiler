# Research: sources/bpf-next/drivers/gpu/drm/arm/display/include/malidp_io.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/include/malidp_io.h`
- Purpose: low-level MMIO helpers for Mali/Komeda register access.
- Important symbols/configuration: `malidp_read32`, `malidp_write32`, `malidp_write64`, `malidp_write32_mask`, `malidp_write_group`.
- Dependencies/integration: wraps Linux `readl`/`writel`; used broadly in D71 and Komeda code to abstract register width and offset handling.
- Risks/study notes: `offset >> 2` assumes 32-bit register spacing and `u32 __iomem *base`; `write64` is split into two 32-bit writes with no explicit barrier/locking, so register semantics must tolerate that ordering.
