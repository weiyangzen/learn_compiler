# Research: sources/bpf-next/sound/soc/amd/vangogh/vg_chip_offset_byte.h

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/amd/vangogh/vg_chip_offset_byte.h`
Purpose: ACP 5.x/Van Gogh register map header with absolute MMIO addresses for DMA, AXI2AXI ATU, clock/reset, misc, PGFSM, scratch, audio buffer, and I2S/BT TDM blocks. Integration is purely as data for low-level ACP drivers; the main study point is block layout and naming consistency, with risk concentrated in hand-maintained absolute-address macros where a wrong constant silently misprograms hardware.
