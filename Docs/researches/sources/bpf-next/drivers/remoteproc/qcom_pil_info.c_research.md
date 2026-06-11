# Research: sources/bpf-next/drivers/remoteproc/qcom_pil_info.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_pil_info.c`
- Purpose: stores Qualcomm PIL relocation information in a dedicated IMEM region for post-mortem analysis.
- Important symbols/config: global `_reloc` cache holds mapped table; `qcom_pil_info_init()` finds `qcom,pil-reloc-info`, maps and zeroes region, and derives entry count from fixed `PIL_RELOC_ENTRY_SIZE`; `qcom_pil_info_store()` finds or allocates an 8-byte-name slot and writes 64-bit base plus 32-bit size in little-endian layout using two `writel()`s for possibly 4-byte-only alignment.
- Dependencies/integration: DT node with compatible `qcom,pil-reloc-info`; exported symbol `qcom_pil_info_store()` for Qualcomm loaders to publish loaded image placement.
- Risks/study notes: region is initialized lazily and globally under a mutex; name matching is truncated to 8 bytes, so collisions are possible; zeroing the full IMEM region on first init is deliberate and affects all slots.
