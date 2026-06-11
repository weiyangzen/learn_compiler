# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_ethtool.c

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_ethtool.c`
Implements ethtool support for the legacy HNS NIC: link settings, pause/coalescing/channels, statistics/string export, register dumps, RSS config access, PHY LED identify, nway reset, and offline loopback self-tests. Key symbols are `hns_ethtool_ops`, `hns_nic_self_test()` with its `__lb_*` helpers, `hns_get_ethtool_stats()`, `hns_get_strings()` / `hns_get_sset_count()`, and the RSS wrappers `hns_get_rss()` / `hns_set_rss()`. It depends on `hns_nic_priv` state, HNAE device ops, PHY MDIO page/register conventions, and the TX/RX machinery from `hns_enet.c` for offline tests. Risks/study points: self-test mutates live device state with resets/loopback/promisc changes, several APIs reject features purely by hardware version or PHY interface, and statistics layout is an aggregate of generic netdev stats plus driver-specific stats so consumer code must keep counts aligned.
