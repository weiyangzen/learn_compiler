# Research: sources/bpf-next/drivers/remoteproc/qcom_common.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_common.c`
- Purpose: Qualcomm remoteproc helper library providing minidump support, GLINK/SMD/SSR/PDM subdevice lifecycles, dump-segment registration, and shared SSR notifier infrastructure.
- Important symbols/config: minidump TOC/region structs mirror SMEM layout; `qcom_minidump()` swaps normal dump segments for SMEM-described regions when subsystem state is valid; subdevice helpers `qcom_add_*_subdev()` fill `rproc_subdev` callbacks; SSR uses global `qcom_ssr_subsystem_list` keyed by subsystem name and `srcu_notifier_head`.
- Dependencies/integration: uses Qualcomm SMEM, MDT/QCOM firmware metadata, GLINK SMEM and SMD RPMSG transports, auxiliary bus for PD Mapper, remoteproc dump-segment APIs, and QCOM-specific public structs from `qcom_common.h`.
- Risks/study notes: minidump path assumes region table contents are trustworthy and re-populates `rproc->dump_segments` manually; SSR subsystem objects are globally cached and never explicitly destroyed here; GLINK unprepare emits `qcom_glink_ssr_notify()` after shutdown.
