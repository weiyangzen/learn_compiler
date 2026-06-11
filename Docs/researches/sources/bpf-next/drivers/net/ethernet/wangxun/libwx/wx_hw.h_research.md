# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_hw.h

Source group: `group-002673-b727bccfbb02`
Grouped report: `Docs/researches/groups/group-002673-b727bccfbb02_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_hw.h`
Purpose: exported declarations for the shared hardware-management layer in `wx_hw.c`.

Important symbols/configuration:
- Covers MDIO, interrupt control, flash/NVM, MAC/VLAN/filter control, RX mode/MTU, RSS, configure/start/stop/reset, MSI-X count discovery, software init, flow control, and stats maintenance.
- Exposes only public/shared entry points; internal helpers in `wx_hw.c` stay private.

Dependencies:
- Pulls in `<linux/phy.h>` and relies on visible shared structs like `struct wx`, `struct wx_ring`, `struct net_device`.

Integration role:
- Main hardware API consumed by higher-level driver files and by sibling modules like `wx_ethtool.c`, `wx_lib.c`, and `wx_ptp.c`.

Risks:
- Large API surface means call ordering matters; the header itself does not document sequencing constraints.

Study notes:
- Handy map of the common hardware services board-specific drivers can call.
