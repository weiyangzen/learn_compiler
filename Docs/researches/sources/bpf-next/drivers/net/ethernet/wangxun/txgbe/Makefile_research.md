# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/Makefile

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/Makefile`
- Kbuild fragment for the TXGBE PF driver.
- Builds `txgbe.o` from main, hardware, PHY, IRQ, FDIR, ethtool, and AML-specific files.
- Integration role: shows TXGBE has more chip-specific code than NGBE, especially for flow director and AML media handling.
- Study note: VF support still comes from `libwx`, not a separate txgbevf object in this subset.
