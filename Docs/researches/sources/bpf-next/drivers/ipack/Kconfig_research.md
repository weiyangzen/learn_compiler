# Research: sources/bpf-next/drivers/ipack/Kconfig

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/ipack/Kconfig`
- Purpose: top-level Kconfig entry for IndustryPack bus support.
- Important symbols/config: `menuconfig IPACK_BUS`, `depends on HAS_IOMEM`, then conditional inclusion of carrier and device sub-Kconfigs.
- Dependencies/integration: gates all IndustryPack carrier/device objects in this subtree.
- Study notes: this is a pure feature switch; the help text clarifies the model of carrier boards hosting IndustryPack modules.
