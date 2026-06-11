# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma1_core_regs.h

Source group: `group-000987-cba76c8b6af6`
Grouped report: `Docs/researches/groups/group-000987-cba76c8b6af6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma1_core_regs.h`
- Purpose: auto-generated MMIO offsets for the Gaudi `DMA1_CORE` block.
- Important symbols/configuration: it mirrors `DMA0_CORE` register naming and layout almost exactly, but at base `0x520000` instead of `0x500000`.
- Dependencies: callers can usually reuse the same field masks as DMA0 core if the prototype is identical; this file only supplies offsets.
- Integration role: enables multi-engine code to target the second DMA core without changing programming model, only the register base.
- Risks: because the layout is near-identical to DMA0, copy/paste bugs can accidentally mix `DMA0_*` masks or base assumptions with `DMA1_*` offsets; any templated code should centralize the per-engine base selection.
- Study notes: this file is useful evidence that the DMA cores are replicated hardware instances with a shared programming interface, which often means driver code should prefer tables/macros over per-engine hand expansion.
