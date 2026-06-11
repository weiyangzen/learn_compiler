# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_core_regs.h

Source group: `group-000987-cba76c8b6af6`
Grouped report: `Docs/researches/groups/group-000987-cba76c8b6af6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_core_regs.h`
- Purpose: auto-generated MMIO offsets for the Gaudi `DMA0_CORE` block.
- Important symbols/configuration: offsets are grouped by engine control, source/destination tensor geometry, commit/completion programming, protection/security, AXI outstanding/rate-limit tuning, error reporting, and debug memory/status.
- Dependencies: pairs directly with `dma0_core_masks.h`; consumers need both offset and field definitions to program the block safely.
- Integration role: provides the fixed register-address ABI for DMA0 core setup, execution, status polling, and debug access.
- Risks: the file contains only addresses, so incorrect pairing with mask definitions or wrong 64-bit split ordering will produce silent MMIO bugs; because this is auto-generated, local edits would desynchronize software from hardware documentation.
- Study notes: the layout is compact and mostly contiguous from `0x500000`; the debug block starts around `0x500200`, which is useful when separating “run-time control” from “inspection” registers in traces.
