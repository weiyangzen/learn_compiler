# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/core.c

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/core.c`
This is the driver’s runtime core: it owns attach/detach, netdev ops, MAC/VIF allocation, wiphy/netdev registration, scan timeout handling, event/high-priority TX workqueues, and RX frame classification via firmware-appended metadata. Key symbols are `qtnf_core_attach()/detach()`, `qtnf_netdev_ops`, `qtnf_core_mac_attach()`, `qtnf_classify_skb()`, and module params `slave_radar`/`dfs_offload`. It integrates commands, transport, cfg80211, switchdev, and PCIe bus backends into a coherent device lifecycle. Main risks are cleanup ordering, notifier/workqueue/rtnl concurrency, and dependence on firmware metadata validity; study `qtnf_core_attach()` and `qtnf_core_mac_attach()` first, then netdev TX/RX paths.
