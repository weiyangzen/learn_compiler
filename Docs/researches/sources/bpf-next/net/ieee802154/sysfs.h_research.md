# Research: sources/bpf-next/net/ieee802154/sysfs.h

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ieee802154/sysfs.h`
- Purpose: small public interface for the ieee802154 sysfs class.
- Important symbols: `wpan_phy_sysfs_init()`, `wpan_phy_sysfs_exit()`, and exported `wpan_phy_class`.
- Dependencies: consumers need the Linux device class type but implementation lives in `sysfs.c`.
- Integration role: lets the rest of the ieee802154 subsystem register/unregister the sysfs class without including internal implementation details.
- Risks: none in the header itself; ABI surface is just init/exit plus class symbol visibility.
- Study notes: useful as the entrypoint map when locating subsystem init order.
