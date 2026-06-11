# Research: sources/bpf-next/include/linux/rpmsg/mtk_rpmsg.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rpmsg/mtk_rpmsg.h`
Purpose: MediaTek-specific rpmsg/remoteproc glue for IPI-backed messaging. Important symbols: `ipi_handler_t`, `struct mtk_rpmsg_info`, and `mtk_rpmsg_create_rproc_subdev()` / `mtk_rpmsg_destroy_rproc_subdev()`.
Dependencies/integration: ties a `platform_device` and remoteproc subdevice to platform-supplied IPI registration/send hooks. Risks/study notes: name service support is optional via `ns_ipi_id`; ownership of handler registration is platform-defined.
