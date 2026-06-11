# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x4_rtr_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x4_rtr_regs.h`
- Auto-generated register offsets for `SRAM_Y0_X4_RTR`, another repeated `IC_RTR` instance.
- Important symbols are the same arbitration and max-credit registers seen in X0-X3, with base addresses now in the `0x211xxx` range.
- Integration role: fifth visible router instance in row `Y0`. Risk/study note: these headers are best treated as generated topology data; any manual edits or hand-maintained duplication in consuming code would be brittle.
