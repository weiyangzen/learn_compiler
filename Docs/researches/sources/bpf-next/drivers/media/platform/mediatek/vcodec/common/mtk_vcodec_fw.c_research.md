# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw.c`
- Purpose: transport-agnostic firmware wrapper dispatch layer.
- Important symbols: `mtk_vcodec_fw_select()` chooses VPU or SCP backend based on runtime type and decoder/encoder role; remaining functions are thin `fw->ops` trampolines.
- Dependencies/integration: couples decoder/encoder device structs to backend initializers from `fw_priv.h`; backend object lifetime is abstracted behind `release`.
- Risks/study notes: error reporting is intentionally thin; almost all semantics live in backend ops tables.
