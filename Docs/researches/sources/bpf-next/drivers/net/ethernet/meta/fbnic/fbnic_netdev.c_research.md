# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_netdev.c

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_netdev.c`
- Purpose: netdevice lifecycle, RX mode/MAC filter synchronization, MTU/XDP/hwtstamp control, aggregate stats export, queue/stat ops wiring, and registration.
- Important symbols/config: `__fbnic_open()/fbnic_stop()` sequence resource allocation, firmware ownership, time/PTP, MAC IRQs, BMC RPC init, RSS/phylink; `__fbnic_set_rx_mode()` drives TCAM/MACDA/TCE rule programming; `fbnic_bpf()` only supports `XDP_SETUP_PROG`; `fbnic_netdev_ops` and `fbnic_stat_ops` define the kernel-facing surface.
- Dependencies/integration: orchestrates helpers from MAC, firmware, phylink, RPC, TX/RX, RSS, PTP, and BMC code; uses `fbnic_check_split_frames()` to reject XDP configurations incompatible with HDS threshold.
- Risks/study notes: RX mode sync uses bounded TCAM space and falls back to promisc/allmulti on `-ENOSPC`; DSN-derived MAC registration fails hard on invalid address to avoid provisioning ambiguity.
