# Research: sources/bpf-next/include/net/dsa.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dsa.h`
Purpose: top-level API for the Distributed Switch Architecture framework. Important symbols: tag protocol IDs and `enum dsa_tag_protocol`; `struct dsa_device_ops` for taggers; core topology objects (`dsa_switch_tree`, `dsa_switch`, `dsa_port`, `dsa_bridge`, `dsa_lag`, `dsa_link`); extensive iteration helpers; and the very large `struct dsa_switch_ops` driver callback table covering setup, phylink, switchdev, VLAN/FDB/MDB, TC, PTP, devlink, LAG/HSR/MRP, tag_8021q, and conduit tracking. Dependencies/integration: this header is the contract between switch silicon drivers, tag drivers, phylink, switchdev, devlink, ethtool, TC, and netdevices. Risks/study notes: many port/switch bitfields are only safe under probe-time or `rtnl_lock()` assumptions; topology helpers assume correctly populated CPU/DSA links; cross-chip bridge/LAG semantics and devlink interop are complex; hot-path helpers like `netdev_uses_dsa()` and generic flow dissection depend on consistent tagger headroom semantics.
