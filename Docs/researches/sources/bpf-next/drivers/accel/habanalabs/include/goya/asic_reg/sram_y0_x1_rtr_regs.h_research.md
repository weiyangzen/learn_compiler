# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x1_rtr_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x1_rtr_regs.h`
- Same auto-generated `IC_RTR` register layout as the X0 SRAM router, but for instance `SRAM_Y0_X1_RTR`.
- Important symbols repeat the HBW/LBW arbitration, credit-max, and debug registers with base addresses in the `0x205xxx` range.
- Integration role: second router instance in the same row. Risk/study note: because names differ only by `X1`, bulk code should avoid hard-coded per-instance logic where a table-driven approach is possible.
