# Research: sources/bpf-next/drivers/interconnect/mediatek/Makefile

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/mediatek/Makefile`
- Purpose: build rules for MediaTek ICC sources.
- Important symbols/configuration: common `icc-emi.o` is built by `CONFIG_INTERCONNECT_MTK_DVFSRC_EMI`; SoC objects are attached to SoC config symbols.
- Dependencies/integration: SoC drivers are thin data-only frontends over `icc-emi.o`.
- Risks/study notes: `mt8196.o` is guarded by `CONFIG_INTERCONNECT_MTK_MT8195` instead of `CONFIG_INTERCONNECT_MTK_MT8196`, which looks like a likely build wiring bug in the visible snippet.
