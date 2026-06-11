# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/Makefile

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/Makefile`
- Purpose: top-level build map for Hisilicon Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_...)` entries wire Kconfig selections to objects/subdirs; `CONFIG_HNS` and `CONFIG_HNS3` recurse into `hns/` and `hns3/`.
- Dependencies/integration: directly matches Kconfig symbol names; `hibmcge/` is a submodule directory rather than a single object.
- Risks/study notes: useful as the quickest manifest of which codepaths belong to the same driver family and which are standalone platform/PCI drivers.
