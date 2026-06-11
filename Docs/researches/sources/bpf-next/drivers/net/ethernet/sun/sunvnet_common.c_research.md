# Research: sources/bpf-next/drivers/net/ethernet/sun/sunvnet_common.c

Source group: `group-002662-d4a599285c78`
Grouped report: `Docs/researches/groups/group-002662-d4a599285c78_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/sunvnet_common.c`
- Shared Sun LDOM virtual networking library implementing VIO attribute negotiation, LDC dring TX/RX, NAPI receive/event handling, TX cleanup timers, multicast propagation to switch ports, and utility entry points exported to `sunvnet.c`.
- Important functions: handshake path `sunvnet_send_attr_common()`, `sunvnet_handle_attr_common()`, `sunvnet_handshake_complete_common()`; data path `sunvnet_start_xmit_common()`, `vnet_rx_one()`, `vnet_walk_rx()`, `vnet_ack()`; lifecycle/helpers `vnet_port_reset()`, `sunvnet_port_free_tx_bufs_common()`, `sunvnet_port_add_txq_common()`.
- Dependencies: VIO/LDC APIs, exported hypervisor dring helpers, NAPI/GRO, checksum/GSO helpers, tracepoints in `trace/events/sunvnet.h`, and the struct/layout contracts from `sunvnet_common.h`.
- Integration role: this file is the real protocol engine. `sunvnet.c` mostly wires device discovery and queue selection into these common routines.
- Concrete risks visible here: `sunvnet_tx_timeout_common()` is stubbed out; `handle_attr_info()` tests `!(xfer_mode | VIO_NEW_DRING_MODE)` which likely fails to reject unsupported modes because it uses `|` instead of `&`; `vnet_rx_one()` computes checksum metadata from descriptor extensions, then later unconditionally sets `skb->ip_summed` based on `switch_port`, which can override earlier checksum decisions.
- Study notes: buffer alignment is a first-class requirement (`VNET_PACKET_SKIP`, 8-byte copies for LDC), TX “start trigger” ordering is carefully documented around `start_cons`, and offload handling may segment or linearize SKBs before mapping to export cookies.
