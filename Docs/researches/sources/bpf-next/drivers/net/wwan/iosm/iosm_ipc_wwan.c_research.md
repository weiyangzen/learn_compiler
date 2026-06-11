# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_wwan.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_wwan.c`
- Purpose: bridges IOSM IPC channels to Linux WWAN netdevices, handling link create/open/stop/tx/rx and per-session flow control.
- Important symbols: `struct iosm_wwan` stores `sub_netlist[]` indexed by session/if_id; `ipc_wwan_link_open()` opens an IPC WWAN channel; `ipc_wwan_link_transmit()` hands skbs to `ipc_imem_sys_wwan_transmit()`; `ipc_wwan_receive()` maps first nibble to IPv4/IPv6 protocol and injects with `netif_rx()`.
- Dependencies/integration: uses WWAN core registration (`wwan_register_ops()`), per-link `wwan_netdev_drvpriv()`, IOSM IMEM WWAN open/close/transmit helpers, and RCU to protect `sub_netlist`.
- Risks/study notes: `dss` parameter is present but unused in the visible RX function; bounds checks enforce valid session IDs; error paths free skbs and update drop stats manually.
