# Research: sources/bpf-next/include/linux/rpmsg/qcom_glink.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rpmsg/qcom_glink.h`
Purpose: Qualcomm GLINK-specific rpmsg helper declarations. Important symbols: `qcom_glink_ssr_notify()`, opaque `struct qcom_glink_smem`, and SMEM register/unregister helpers guarded by config.
Dependencies/integration: used by Qualcomm remoteproc/rpmsg stacks for subsystem restart notification and SMEM-backed link setup. Risks/study notes: config-off paths silently noop or return `NULL`, so callers must branch on availability.
