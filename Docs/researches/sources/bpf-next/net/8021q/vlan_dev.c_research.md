# Research: sources/bpf-next/net/8021q/vlan_dev.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/vlan_dev.c`
- Purpose: netdevice implementation for VLAN virtual interfaces.
- Important symbols: TX/header functions `vlan_dev_hard_header()`, `vlan_dev_hard_start_xmit()`, lifecycle ops `vlan_dev_{init,open,stop,free}()`, QoS map APIs `vlan_dev_set_{ingress,egress}_priority()`, `vlan_dev_change_flags()`, `vlan_setup()`, `vlan_netdev_ops`, optional MACsec/FCoE/netpoll passthroughs.
- Dependencies: Ethernet/macsec/ethtool APIs, `vlan.h`, `vlanproc.h`, lower-device ndo delegation.
- Integration role: makes VLAN devices look like ordinary Ethernet netdevices while forwarding almost all actual I/O and capability handling to the real device, optionally inserting software VLAN headers or HW accel tags.
- Risks: many behaviors depend on `VLAN_FLAG_REORDER_HDR`, `LOOSE_BINDING`, `BRIDGE_BINDING`, `GVRP`, `MVRP`; state interactions are subtle. Stats are per-CPU and partially 32-bit (`rx_errors`, `tx_dropped`). Real-device address sync and unicast filter sync can be error-prone if callers violate open/close sequencing.
- Study notes: `ndo_fill_forward_path` records VLAN encapsulation into path context; `vlan_dev_init()` also acquires a tracked ref on the real device via `netdev_hold()`.
