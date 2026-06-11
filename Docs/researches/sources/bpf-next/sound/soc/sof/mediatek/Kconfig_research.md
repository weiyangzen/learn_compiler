# Research: sources/bpf-next/sound/soc/sof/mediatek/Kconfig

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/Kconfig`
- Purpose: Kconfig entrypoint for MediaTek SOF support.
- Important symbols/configuration: `SND_SOC_SOF_MTK_TOPLEVEL` gates the family; `SND_SOC_SOF_MTK_COMMON` auto-selects `SND_SOC_SOF`, OF support, `SND_SOC_SOF_IPC3`, Xtensa, and compress; SoC-specific toggles are `SND_SOC_SOF_MT8186` and `SND_SOC_SOF_MT8195`.
- Dependencies/integration: MTK support is OF-only here and explicitly tied to `MTK_ADSP_IPC`; this subset is IPC3-only, not IPC4.
- Risks: platform enablement is split across common and per-SoC symbols, so missing `MTK_ADSP_IPC` disables the drivers even if SOF core is present.
- Study notes: this file establishes that the MediaTek code in this subset is using the older IPC3 stack.
