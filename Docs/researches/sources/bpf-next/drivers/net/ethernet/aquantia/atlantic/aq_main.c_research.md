# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_main.c

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_main.c`
- Purpose: top-level Atlantic netdev glue: alloc/open/close, TX dispatch, MTU/feature changes, multicast, VLAN callbacks, MQPRIO offload setup, XDP attach/detach, timestamp config, module init/exit, and driver workqueue creation.
- Important symbols: `aq_ndev_alloc`, `aq_ndev_open`, `aq_ndev_close`, `aq_ndev_start_xmit`, `aq_ndev_set_features`, `aq_ndo_setup_tc`, `aq_xdp_setup`, `aq_ndev_ops`, `aq_ndev_wq`, and exported static key `aq_xdp_locking_key`.
- Dependencies/integration: sits above `aq_nic`, `aq_pci_func`, `aq_ethtool`, `aq_filters`, `aq_ptp`, and `aq_hw_utils`. This file binds the visible Atlantic subsystems into a netdevice.
- Risks: feature-triggered restart paths call `aq_ndev_close()`/`aq_ndev_open()` and ignore the reopen result; `aq_ndev_change_mtu()` logs the current MTU instead of the requested one on one error path; PTP TX routing depends on header inspection in the fast path and is firmware/hardware limitation driven.
