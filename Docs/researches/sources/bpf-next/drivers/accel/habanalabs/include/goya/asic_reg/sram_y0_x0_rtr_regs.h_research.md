# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x0_rtr_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x0_rtr_regs.h`
- Auto-generated register offsets for one internal SRAM router instance, `SRAM_Y0_X0_RTR`, based on prototype `IC_RTR`.
- Important groups: separate HBW and LBW arbitration registers for read requests, data, and write responses; per-direction max-credit registers; and debug arbitration/max registers.
- Integration role: exposes one tile-local router’s arbitration state/tuning points. Risk is mostly coordination: this file names only the X0 instance, so code that spans tiles must select the correct instance header or derive offsets elsewhere. Study notes: compare with the other `sram_y0_xN_rtr_regs.h` files; the layout is identical and only base offsets change.
