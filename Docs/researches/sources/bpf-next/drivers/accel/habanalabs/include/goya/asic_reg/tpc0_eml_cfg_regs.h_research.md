# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_eml_cfg_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_eml_cfg_regs.h`
Purpose: auto-generated MMIO register addresses for the `TPC0_EML_CFG` debug/trace block.

Important symbols/configuration: `mmTPC0_EML_CFG_DBG_CNT`/`DBG_STS` anchor the block at `0x3040000`; there are repeated indexed register banks for physical, virtual, scratchpad, AGU, AXI HBW/LBW address probes; `DBG_AXIHBWDATA_0..31` indicates a wide capture/data window; trace controls live at `0x3040300+`; instruction insertion slots `DBG_INST_INSERT_0..7` end at `DBG_INST_INSERT_CTL`.

Dependencies/integration role: pairs naturally with `tpc0_eml_cfg_masks.h`. This is a dense hardware debug register map likely used only by specialized bring-up, validation, or crash-analysis code.

Risks: the sheer number of sequential registers makes off-by-one index bugs likely; wide replicated banks imply callers need their own indexing conventions since the header provides only flattened register names; debug features can be intrusive.

Study notes: the address layout is highly regular and grouped by probe type, which suggests the generator followed hardware table descriptions directly. `0x30403xx` is the compact trace/instruction-control subregion.
