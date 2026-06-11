# Research: sources/bpf-next/sound/soc/sof/mediatek/mtk-adsp-common.h

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/mtk-adsp-common.h`
- Purpose: declarations for shared MediaTek SOF helpers.
- Important symbols/configuration: defines `EXCEPT_MAX_HDR_SIZE` and `MTK_ADSP_STACK_DUMP_SIZE`; declares dump, IPC, BAR-index, and PCM helper entrypoints.
- Dependencies/integration: included by MTK platform drivers and common source.
- Risks: constants encode expectations about panic header size and stack dump length.
- Study notes: small header, but it marks the common surface exposed to per-SoC drivers.
