# Research: sources/bpf-next/drivers/net/ethernet/atheros/alx/hw.h

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/hw.h`
- Purpose: shared ALX hardware ABI header covering descriptor layouts, register-facing bitfields, device state, stats schema, and MMIO accessors.
- Important symbols: descriptor structs `alx_txd`, `alx_rfd`, `alx_rrd`; `struct alx_hw_stats`; `struct alx_hw`; ISR groups such as `ALX_ISR_MISC/FATAL/ALERT`; helper macros `ALX_GET_FIELD` and `ALX_SET_FIELD`.
- Dependencies: PCI, MDIO, VLAN, and `reg.h`.
- Integration role: main.c, ethtool.c, and hw.c all depend on this as the canonical descriptor and state contract.
- Risks/study notes: the large descriptor comments are part of the offload ABI and explain how TSO/checksum descriptors must be populated; stats layout must remain synchronized with `alx_gstrings_stats` in `ethtool.c`; `hw->mdio` embeds the generic MII ioctl surface used by `main.c`.
