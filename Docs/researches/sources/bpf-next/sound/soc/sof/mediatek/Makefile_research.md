# Research: sources/bpf-next/sound/soc/sof/mediatek/Makefile

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/Makefile`
- Purpose: build wiring for MediaTek SOF objects.
- Important symbols/configuration: `mtk-adsp-common.o` is built under `CONFIG_SND_SOC_SOF_MTK_COMMON`; subdirectories `mt8195/` and `mt8186/` are selected by their SoC configs.
- Dependencies/integration: mirrors the Kconfig split between common helpers and per-SoC implementations.
- Risks: none in logic, but it confirms common code is mandatory for both SoCs.
- Study notes: use this as the file-level map for the MTK subtree.
