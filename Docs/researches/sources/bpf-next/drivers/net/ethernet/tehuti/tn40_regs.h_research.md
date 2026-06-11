# Research: sources/bpf-next/drivers/net/ethernet/tehuti/tn40_regs.h

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/tehuti/tn40_regs.h`
- Purpose: TN40xx register/bitfield catalog covering FIFO windows, ISR/IMR bits, MAC filter flags, MDIO status fields, and reset/control registers.
- Important symbols: register families `TN40_REG_TX*`, `TN40_REG_RX*`, `TN40_REG_ISR*`, `TN40_REG_MDIO_*`, `TN40_REG_CTRLST`, `TN40_REG_RST_*`; masks `TN40_TXF_WPTR_WR_PTR`, `TN40_IR_*`, `TN40_GMAC_RX_FILTER_*`, `TN40_CLKPLL_*`; MDIO extractors `TN40_GET_MDIO_BUSY`, `TN40_GET_MDIO_RD_ERR`.
- Dependencies/integration: pulled in by `tn40.h`, then used across `tn40.c`, `tn40_mdio.c`, and `tn40_phy.c`.
- Risks: `TN40_REG_CTRLST_BASE` references `REG_CTRLST_PRM_ENA` instead of `TN40_REG_CTRLST_PRM_ENA`, which looks like a typo if the macro is ever used; the file is purely macro-based, so there is no type safety around address-space mixups.
- Study notes: the file is the TN40 hardware map; the split between FIFO configuration (`0x4000` range), interrupt control (`0x5100` range), and MAC/MDIO control (`0x6000`/`0x7000` ranges) mirrors the structure of `tn40.c`.
