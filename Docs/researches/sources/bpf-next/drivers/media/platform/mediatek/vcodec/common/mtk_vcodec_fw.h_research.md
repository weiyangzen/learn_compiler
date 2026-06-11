# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw.h`
- Purpose: public firmware abstraction API.
- Important symbols: `enum mtk_vcodec_fw_type`, `enum mtk_vcodec_fw_use`, opaque `struct mtk_vcodec_fw`, `mtk_vcodec_ipi_handler`, and the exported API for load/capability/map/IPI operations.
- Dependencies/integration: includes both SCP and legacy VPU transport headers because callers do not know backend choice up front.
- Risks/study notes: `fw_use` is part of backend init because encoder/decoder resolve the parent platform device differently.
