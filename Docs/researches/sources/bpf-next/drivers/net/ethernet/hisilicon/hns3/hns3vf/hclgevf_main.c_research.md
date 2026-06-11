# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_main.c

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_main.c`
- Core VF driver implementation for the HNS3 virtual function path: PCI bring-up/teardown, command queue init, mailbox-driven PF/VF control plane, queue/vector allocation, RSS/VLAN/MAC/promisc configuration, reset handling, and `hnae3_ae_ops` registration.
- Important symbols include `hclgevf_ops`, `ae_algovf`, `hclgevf_init_hdev()/uninit_hdev()`, `hclgevf_reset_*()` state machine, service workqueue entrypoints, mailbox-backed getters/setters like `hclgevf_set_vlan_filter()`, `hclgevf_set_rss()`, `hclgevf_set_mac_addr()`, and interrupt plumbing via `hclgevf_misc_irq_handle()`.
- Dependencies are heavy on shared HNS3 common layers (`hclge_comm_*`, `hnae3`, mailbox structs/opcodes, devlink, tracepoints) plus Linux PCI/netdev/ethtool/rtnl/workqueue APIs; this file is the integration hub that translates generic `hnae3` callbacks into VF-specific mailbox or register operations.
- Main risks are concurrency and state coupling: reset, mailbox, and periodic service all share flags/bitmaps/lists; MAC/VLAN sync intentionally defers failed operations across resets; synchronous mailbox waits can fail if `CMD_DISABLE` races with PF reset; vector bookkeeping and TQP/resource counts must stay consistent with firmware-reported limits.
- Study notes: follow `hclgevf_init_hdev()` and `hclgevf_reset_hdev()` first, then the service task (`reset` -> `mailbox` -> `periodic`), then resource shaping (`query_vf_resource`, RSS/TQP/vector setup), then user-facing config paths exposed through `hclgevf_ops`.
