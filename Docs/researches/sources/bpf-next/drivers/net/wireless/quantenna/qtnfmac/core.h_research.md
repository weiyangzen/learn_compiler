# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/core.h

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/core.h`
This header defines the core in-memory model: `qtnf_vif`, `qtnf_wmac`, `qtnf_mac_info`, `qtnf_hw_info`, station list helpers, constants like `QTNF_MAX_INTF`, and small inline helpers such as `qtnf_netdev_get_priv()` and `qtnf_hwcap_is_set()`. It is the central dependency point for most files in this subset, bridging cfg80211/netdev state, bus state, and firmware capability data. The main risk is shared mutable state spread across workqueues, IRQ-adjacent paths, and cfg80211 callbacks; study note: track ownership of `netdev`, `scan_req`, band/capability buffers, and per-VIF work items.
