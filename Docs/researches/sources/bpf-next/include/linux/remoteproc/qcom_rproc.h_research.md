# Research: sources/bpf-next/include/linux/remoteproc/qcom_rproc.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/remoteproc/qcom_rproc.h`
Purpose: Qualcomm subsystem-restart notification interface for remoteproc-backed processors. It defines the notification phases in `enum qcom_ssr_notify_type`, payload `struct qcom_ssr_notify_data`, and registration helpers guarded by `CONFIG_QCOM_RPROC_COMMON`. Integration role is event fanout: external components can subscribe to remote processor powerup/shutdown/crash transitions without owning the core driver. Risk is mostly around optional availability and ordering assumptions across the four notification stages.
