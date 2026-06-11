# Research: sources/bpf-next/drivers/media/common/b2c2/flexcop-sram.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-sram.c`
- Purpose: configures external SRAM type, routing, and WAN/SRAMDMA control bits for FlexCop chips.
- Important symbols: `flexcop_sram_init()` selects SRAM chip mode from chip revision; `flexcop_sram_set_dest()` programs `sram_dest_reg_714`; `flexcop_wan_set_speed()` and `flexcop_sram_ctrl()` expose simple exported register controls.
- Dependencies: uses revision info from `flexcop_determine_revision()`, register fields in `wan_ctrl_reg_71c` and `sram_dest_reg_714`, and `udelay`.
- Integration role: SRAM initialization is part of device bring-up in `flexcop_device_initialize()`; destination and control exports are likely used by bus-specific DMA/transport code not shown here.
- Risks: FlexCop II/IIb reject `FC_SRAM_DEST_TARGET_FC3_CA`; there is an unconditional `udelay(1000)` with a FIXME, implying uncertain hardware timing requirements; large commented-out legacy detection code is not compiled and should not be assumed active.
- Study notes: visible live code is minimal and revision-driven; the `#if 0` block is historical reference for raw SRAM probing, not current behavior.
