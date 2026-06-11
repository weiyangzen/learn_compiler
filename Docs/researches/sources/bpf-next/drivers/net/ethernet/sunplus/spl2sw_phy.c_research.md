# Research: sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_phy.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_phy.c`
Provides phylib connection/removal and the link-change callback that mirrors PHY link/speed/duplex/pause state into RMII force-mode bits. It integrates per-netdev PHYs onto shared MAC state; the visible risk is concurrent link callbacks for two ports racing on the same `L2SW_MAC_FORCE_MODE` register without extra locking.
