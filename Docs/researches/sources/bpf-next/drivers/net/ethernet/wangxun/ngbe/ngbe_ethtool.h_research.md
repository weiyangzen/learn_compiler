# Research: sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_ethtool.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_ethtool.h`
- Minimal header exporting `ngbe_set_ethtool_ops`.
- Integration role: called from `ngbe_probe` to bind the device’s ethtool table.
- Study note: no NGBE-specific ethtool ABI beyond what `ngbe_ethtool.c` installs.
