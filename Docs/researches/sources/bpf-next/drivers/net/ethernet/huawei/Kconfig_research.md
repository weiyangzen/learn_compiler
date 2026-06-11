# Research: sources/bpf-next/drivers/net/ethernet/huawei/Kconfig

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/Kconfig`
- Top-level Huawei Ethernet vendor menu enabling driver family selection.
- Important configuration symbol is `NET_VENDOR_HUAWEI`, default `y`, which gates inclusion of `hinic` and `hinic3` submenus.
- Integration role is purely build-time plumbing inside the kernel driver hierarchy.
- Risk is low; only noteworthy detail is this tree is separate from the Hisilicon `hns3` subtree shown above.
