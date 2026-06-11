# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_hw.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_hw.h`
- Public header for TXGBE hardware helper exports.
- Exposes secure-TX-path gating, EEPROM checksum validation, and full hardware reset.
- Integration role: used by main driver, AML helpers, and potentially PHY/control code.
- Study note: the secure-TX-path API is important because FDIR and link bring-up briefly gate protected datapaths.
