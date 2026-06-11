# Research: sources/bpf-next/drivers/net/ethernet/sun/sunvnet.c

Source group: `group-002662-d4a599285c78`
Grouped report: `Docs/researches/groups/group-002662-d4a599285c78_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/sunvnet.c`
- Front-end Sun LDOM virtual network driver. It creates/owns `net_device` instances, discovers logical ports via machine description/VIO, attaches ethtool ops and queue selection, and delegates most transport logic to `sunvnet_common.c`.
- Important symbols: supported protocol versions `vnet_versions`, port lookup helpers `__tx_port_find()`/`vnet_select_queue()`, per-device creation `vnet_new()` and reuse `vnet_find_or_create()`, and VIO probe/remove via `vnet_port_probe()`/`vnet_port_remove()`.
- Dependencies: VIO/LDC/MDESC infrastructure, `sunvnet_common.h`, RCU list traversal, NAPI, ethtool stats plumbing, and SPARC hypervisor networking APIs.
- Integration role: one `struct vnet` netdevice can aggregate multiple `vnet-port` peers sharing the same `local-mac-address`; per-port state lives in `struct vnet_port` and common code handles the handshake/dring dataplane.
- Risks/study notes: shared global `vnet_list` is mutex-protected while per-port membership uses RCU and `vp->lock`; queue selection falls back to a `switch_port` if no exact remote MAC match exists; stats exported through ethtool are a mix of device totals and per-port counters.
