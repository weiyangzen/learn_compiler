# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_nrtr_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_nrtr_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC0_NRTR` interface/router block.

Important symbols/configuration: credit registers begin at `0xE00100`; debug arbitration windows sit in `0xE00300`; split-transaction controls occupy `0xE00400` onward; there are 8 HBW range slots (`MASK/BASE _0..7`) and 16 LBW range slots (`MASK/BASE _0..15`); control ends with regulator and scramble registers at `0xE00590` and `0xE00600+`.

Dependencies/integration role: address companion to `tpc0_nrtr_masks.h`. It defines the concrete per-instance MMIO map for fabric-control programming.

Risks: indexed range tables are flattened into unique names, so callers must impose their own iteration logic; a wrong instance base would program the wrong TPC fabric block with valid-looking values.

Study notes: the register layout mirrors the conceptual groups in the mask header and makes the hardware resource counts explicit: 10 split coefficients, 8 HBW regions, 16 LBW regions.
