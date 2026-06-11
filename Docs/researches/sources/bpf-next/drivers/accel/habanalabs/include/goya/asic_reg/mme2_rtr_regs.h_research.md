# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme2_rtr_regs.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme2_rtr_regs.h`
Auto-generated MMIO register map for the `MME2_RTR` router block, exposing raw offsets only. The file groups controls for HBW/LBW arbitration (`*_RD_RQ_*_ARB`, `*_WR_RS_*_ARB`), credit limits (`*_MAX_CREDIT`), debug arbitration, traffic splitting (`SPLIT_COEF_*`, `SPLIT_CFG`, timeout/saturation registers), address range filters (`HBW_RANGE_*`, `LBW_RANGE_*`), regulator/result registers (`RGLTR*`), and scrambling (`SCRAMB_EN`, `NON_LIN_SCRAMB`).

Dependencies are structural rather than textual: driver code needs these offsets plus bitfield/mask headers or hand-coded bit packing to program the router. Integration role is low-level hardware bring-up/tuning for the MME2 data path. Risks: there is no semantic typing or field documentation, so misuse is easy; the header is instance-specific and easy to confuse with `mme3..mme6`; the symbol `mmMME2_RTR_WPLIT_WR_TST_TOLEN` looks like a generator typo and should be treated carefully when searching or scripting. Study note: the map is identical in layout to later MME RTR instances, so the main distinguishing detail is the base address window starting at `0x80100`.
