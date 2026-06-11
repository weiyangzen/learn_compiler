# Research: sources/bpf-next/include/linux/rpmsg/qcom_smd.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rpmsg/qcom_smd.h`
Purpose: Qualcomm SMD-backed rpmsg edge registration interface. Important symbols: opaque `struct qcom_smd_edge` and `qcom_smd_register_edge()` / `qcom_smd_unregister_edge()`.
Dependencies/integration: a thin adapter layer between device-tree-described edges and the rpmsg transport implementation. Risks/study notes: like GLINK, config-off stubs return `NULL`/noop.
