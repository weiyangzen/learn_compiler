# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme5_rtr_regs.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme5_rtr_regs.h`
Register-offset header for `MME5_RTR`, generated from the common `MME_RTR` block definition. The visible organization is unchanged: HBW/LBW read/write arbiters, max arbitration weights, credit controls, debug channels, split policy tables and timeouts, range-hit/mask/base filters for HBW and LBW, regulator/result registers, and scrambler toggles.

The file’s dependency model is the same as the other RTR headers: it must be paired with code that understands field layout and hardware sequencing. Its integration role is to let driver code target the fifth MME router instance specifically. Risks: repeated symbol patterns make copy/paste bugs likely; no compile-time distinction exists between address classes; the apparent typo `WPLIT_WR_TST_TOLEN` persists here too. Study note: base addresses shift to `0x140100`, reinforcing that the instance maps are template-generated.
