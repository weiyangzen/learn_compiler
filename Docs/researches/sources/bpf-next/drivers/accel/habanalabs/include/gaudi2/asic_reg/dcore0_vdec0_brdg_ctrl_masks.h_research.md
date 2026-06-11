# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_masks.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_masks.h`
- Purpose: bitfield definitions for the VDEC bridge control block.
- Important symbols: masks cover clock/idle/graceful-stop control, interrupt causes and masks, AXI protocol violation causes, per-client GIC/MSI-X flow and wait counters, decoder APB/HBW/LBW protection setup, statistics/free-run counters, AXI split configuration, hardware-event tracing, and terminal error-response policies.
- Dependencies/integration: directly pairs with `dcore0_vdec0_brdg_ctrl_regs.h`; consumers use this file to encode/decode the bridge controller’s register fields.
- Risks/study notes: repeated per-client field families increase chances of copy/paste mistakes; some fields are sticky error indicators or clear bits, but that lifecycle is not visible here.
