# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_vpu.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_vpu.c`
- Purpose: legacy VPU-backed implementation of the firmware abstraction.
- Important symbols: ops call `vpu_load_firmware`, capability queries, DMEM mapping, and VPU IPI helpers; reset handlers mark all contexts `MTK_STATE_ABORT` on watchdog timeouts; `mtk_vcodec_fw_vpu_init()` acquires the VPU platform device and registers the watchdog callback.
- Dependencies/integration: selected when DT exposes `mediatek,vpu`; tightly coupled to older `mtk_vpu` APIs and reset IDs.
- Risks/study notes: watchdog reset handlers touch every context under `dev_ctx_lock`, so recovery is coarse-grained; `vpu_ipi_send()` ignores the abstraction’s `wait` parameter.
