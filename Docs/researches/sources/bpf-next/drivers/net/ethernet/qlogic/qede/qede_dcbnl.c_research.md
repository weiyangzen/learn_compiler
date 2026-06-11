# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_dcbnl.c

Source group: `group-002623-6baf08a4e173`
Grouped report: `Docs/researches/groups/group-002623-6baf08a4e173_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_dcbnl.c`
- Thin DCBNL adapter layer that exposes `qed` DCB operations through Linux `struct dcbnl_rtnl_ops`.
- Nearly every function just does `netdev_priv()` and forwards to `edev->ops->dcb->...`, so the real behavior lives in the lower `qed` backend. The local file’s main job is type adaptation and registration through `qede_set_dcbnl_ops()`.
- `qede_dcbnl_ops` covers both legacy and IEEE/CEE-style DCB controls: state toggles, priority groups, PFC, app mappings, DCBX mode, peer information, and IEEE ETS/PFC/app handlers.
- One local behavior difference is `qede_dcbnl_ieee_setapp()`, which first updates the kernel’s DCB app table via `dcb_ieee_setapp()` and only then forwards the change to hardware.
- Dependencies are `net/dcbnl.h`, RTNL/netdev plumbing, and a fully initialized `edev->ops->dcb` table. There are no local NULL checks, so safe use depends on the driver only attaching these ops when DCB support is actually present.
- Risk/study note: `qede_dcbnl_getpermhwaddr()` copies `netdev->dev_addr`, which is the current MAC address, not an obviously immutable permanent-address source.
