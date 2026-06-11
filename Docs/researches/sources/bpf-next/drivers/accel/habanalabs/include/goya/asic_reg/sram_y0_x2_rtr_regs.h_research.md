# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x2_rtr_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x2_rtr_regs.h`
- Auto-generated register offsets for router instance `SRAM_Y0_X2_RTR`.
- Important layout is unchanged: HBW/LBW request/data/response arbiters, max-credit controls, and debug views.
- Integration role: another identical fabric-node definition, useful for per-router tuning or diagnostics. Risk/study note: identical structure means abstraction is straightforward, but human review can miss instance mismatches because only the address block changes.
