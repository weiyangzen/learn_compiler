# Research: sources/bpf-next/drivers/net/ethernet/ezchip/nps_enet.h

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/ezchip/nps_enet.h`
- Purpose: hardware contract for the EZchip NPS management Ethernet driver.
- Important symbols/config: default tuning values (`NPS_ENET_NAPI_POLL_WEIGHT`, max frame length, default MAC config values), register offsets, bit masks/shifts for TX/RX control and MAC config, and private state struct `nps_enet_priv`.
- Dependencies: consumed exclusively by `nps_enet.c`; uses big-endian MMIO accessors via `nps_enet_reg_set/get()`.
- Integration role: centralizes register semantics and cached config state (`ge_mac_cfg_2_value`, `ge_mac_cfg_3_value`) shared across mode-setting functions.
- Study notes: the accessors always use `ioread32be`/`iowrite32be`, so endianness is fixed at the driver boundary rather than runtime-configurable.
