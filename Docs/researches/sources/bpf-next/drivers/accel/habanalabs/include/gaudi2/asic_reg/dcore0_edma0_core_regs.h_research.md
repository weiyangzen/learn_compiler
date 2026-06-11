# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_regs.h`
MMIO register offsets for the `DCORE0_EDMA0_CORE` DMA engine. It exposes the full engine control/status surface corresponding to `dcore0_edma0_core_masks.h`: configuration, read/write limits, errors, live status, debug, power-loopback, L2H filtering, and APB enablers. Dependency is tight on the mask header for bitfield composition and on the EDMA0 context headers for actual work submission. Integration role is the per-engine control shell around the EDMA0 datapath. Study note: address segmentation mirrors the KDMA core, reinforcing that software can often share programming patterns across instances.
