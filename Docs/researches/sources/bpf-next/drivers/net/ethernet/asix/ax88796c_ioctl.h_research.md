# Research: sources/bpf-next/drivers/net/ethernet/asix/ax88796c_ioctl.h

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_ioctl.h`
- Purpose: shared declarations for AX88796C ethtool/ioctl/MDIO entry points.
- Important symbols: `ax88796c_ethtool_ops`, MDIO read/write prototypes, and `ax88796c_ioctl()`.
- Dependencies: ethtool/netdevice APIs plus `ax88796c_main.h`.
- Integration role: lets `main.c` hook the ethtool and ioctl surfaces while keeping the implementation split out.
- Study notes: power-management helper prototypes are declared here, but their implementations are not visible in the provided subset, so their behavior cannot be inferred from this prompt alone.
