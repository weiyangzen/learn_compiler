# Research: sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/Makefile

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/Makefile`
- Kbuild fragment for the NGBE PF driver.
- Builds one module/object `ngbe.o` from `ngbe_main.o`, `ngbe_hw.o`, `ngbe_mdio.o`, and `ngbe_ethtool.o`.
- Integration role: shows NGBE reuses common `libwx` code and adds only a small chip-family layer.
- Study note: SR-IOV/VF support is pulled in indirectly from `libwx`, not listed here.
