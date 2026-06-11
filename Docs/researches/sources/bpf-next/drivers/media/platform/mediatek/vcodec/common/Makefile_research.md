# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/Makefile

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/Makefile`
- Purpose: common-object build rules for the vcodec subsystem.
- Important symbols/config: `mtk-vcodec-common.o` aggregates interrupt/util/fw shims; backend-specific source files are added when `CONFIG_VIDEO_MEDIATEK_VCODEC_VPU` or `_SCP` is enabled; debugfs support builds a separate `mtk-vcodec-dbgfs.o`.
- Dependencies/integration: this is where the abstract firmware layer gets concretized into VPU and/or SCP backends.
- Risks/study notes: build enables both backends if both configs are on; runtime code later chooses one.
