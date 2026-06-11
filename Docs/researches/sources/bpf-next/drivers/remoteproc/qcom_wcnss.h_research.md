# Research: sources/bpf-next/drivers/remoteproc/qcom_wcnss.h

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_wcnss.h`
- Purpose: Small interface header for the WCNSS/Iris split.
- Important symbols/configuration: `struct wcnss_vreg_info` defines regulator name, voltage range, load, and a `super_turbo` flag; exported Iris control APIs are `qcom_iris_probe/remove/enable/disable`.
- Dependencies: Declares only opaque `qcom_iris` and `qcom_wcnss`.
- Integration role: Shared contract between `qcom_wcnss.c` and `qcom_wcnss_iris.c`.
- Risks and study notes: `super_turbo` is defined here but unused in the visible implementation subset, so either other code consumes it or it is vestigial within this slice.
