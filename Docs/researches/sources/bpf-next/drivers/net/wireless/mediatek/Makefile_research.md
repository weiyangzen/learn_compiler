# Research: sources/bpf-next/drivers/net/wireless/mediatek/Makefile

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/Makefile`
- Purpose: top-level MediaTek wireless build dispatcher.
- Important symbols/config: `obj-$(CONFIG_MT7601U)` and `obj-$(CONFIG_MT76_CORE)` route compilation into the `mt7601u/` and `mt76/` subtrees.
- Dependencies/integration/risk/study: depends entirely on Kconfig-selected symbols. Its integration role is directory-level object inclusion into the kernel build. Risk is low; it is useful mainly for understanding that `mt76` is the shared core subtree, while `mt7601u` is separate.
