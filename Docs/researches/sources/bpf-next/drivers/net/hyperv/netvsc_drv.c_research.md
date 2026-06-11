# Research: sources/bpf-next/drivers/net/hyperv/netvsc_drv.c

Source group: `group-002682-d96e57826743`
Grouped report: `Docs/researches/groups/group-002682-d96e57826743_research.md`

## `sources/bpf-next/drivers/net/hyperv/netvsc_drv.c`
- Purpose: main Hyper-V synthetic NIC driver. It owns `net_device` lifecycle, TX/RX datapath selection between synthetic and VF devices, XDP handoff, ethtool controls, suspend/resume, and VF notifier handling.
- Important symbols/config: module params `ring_size`, `debug`; `device_ops` and `ethtool_ops`; `netvsc_xmit`, `netvsc_recv_callback`, `netvsc_linkstatus_callback`; detach/attach helpers (`netvsc_detach`, `netvsc_attach`) used for MTU/channel/ringparam reconfiguration; global `netvsc_dev_list` for VF matching by PCI slot/MAC.
- Dependencies/integration: heavily coupled to `hyperv_net.h` types and helpers (`netvsc_send`, `rndis_filter_*`, `netvsc_xdp_*`, `netvsc_switch_datapath`), Linux netdev/ethtool/XDP APIs, VMBus channels, and RCU/RTNL synchronization. It also mirrors state into an associated VF netdev when SR-IOV is present.
- Risks: concurrency is the dominant complexity: RCU dereferences, notifier callbacks, delayed work, RTNL locking, and VF namespace moves can race with removal/reprobe. TX path mutates SKBs in place for RNDIS/VLAN/GSO/checksum offload, so headroom assumptions and rollback paths matter. Feature toggles are reconfiguration-heavy: MTU, channel count, and ring params all tear down and reattach the device, with manual rollback on failure.
- Study notes: trace the main control flows in this order: `netvsc_probe` -> `rndis_filter_device_add`/register -> `netvsc_open` -> `netvsc_xmit`/`netvsc_recv_callback`; separately trace VF lifecycle via `netvsc_netdev_event` and link changes via `netvsc_link_change`. The ethtool/statistics code is extensive but mostly aggregation over per-channel/per-CPU counters.
