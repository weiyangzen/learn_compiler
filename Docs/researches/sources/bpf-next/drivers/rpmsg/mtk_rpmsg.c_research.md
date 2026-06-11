# Research: sources/bpf-next/drivers/rpmsg/mtk_rpmsg.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/rpmsg/mtk_rpmsg.c`
- Purpose: MediaTek SCP RPMsg transport built around IPI registration rather than shared vrings, integrated as an `rproc_subdev`.
- Key symbols: `mtk_rpmsg_rproc_subdev` manages endpoint registration, ns endpoint, and dynamically discovered channels; `__mtk_create_ept()` binds an RPMsg endpoint to a MediaTek IPI ID; `mtk_rpmsg_ns_cb()` turns name-service announcements into `rpmsg_device` registrations.
- Dependencies/integration: depends on platform-specific `mtk_rpmsg_info` callbacks (`register_ipi`, `send_ipi`, etc.), remoteproc subdevice lifecycle (`prepare/stop/unprepare`), and RPMsg core helpers.
- Risks/study notes: dynamic channels are tracked in a mutex-protected list and registered asynchronously via workqueue; correctness hinges on cleanup ordering in `stop()` to avoid late device creation after teardown.
