# Research: sources/bpf-next/sound/soc/sof/mediatek/adsp_helper.h

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/adsp_helper.h`
- Purpose: shared MediaTek private data definitions for DSP resource mappings and IPC state.
- Important symbols/configuration: `struct mtk_adsp_chip_info` holds physical/virtual bases and sizes for SRAM/DRAM/config/security/bus windows plus DRAM remap offset; `struct adsp_priv` links `snd_sof_dev`, `mtk_adsp_ipc`, clock handles, optional address translation callbacks, and platform-private data.
- Dependencies/integration: included by both MT8186/MT8195 platform files and common MTK helper code.
- Risks: structure fields encode platform assumptions about memory windows and BAR-style mappings; address-translation callbacks exist but are unused in the visible subset.
- Study notes: this is the common per-device state carried in `sdev->pdata->hw_pdata`.
