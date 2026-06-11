# Research: sources/bpf-next/include/linux/mfd/qcom_rpm.h

Source group: `group-003779-47a9ac0cff72`
Grouped report: `Docs/researches/groups/group-003779-47a9ac0cff72_research.md`

## `sources/bpf-next/include/linux/mfd/qcom_rpm.h`
- Purpose: minimal public API for Qualcomm RPM writes from client drivers.
- Important symbols/configuration: opaque `struct qcom_rpm`, state selectors `QCOM_RPM_ACTIVE_STATE` and `QCOM_RPM_SLEEP_STATE`, and `qcom_rpm_write()` taking `state`, `resource`, a `u32` payload buffer, and element count.
- Dependencies/integration: only depends on basic types; downstream power/clock/regulator consumers use this header to issue RPM requests without depending on implementation details.
- Risks/study notes: the resource IDs and buffer format are completely opaque here, so this header alone is not enough to build correct requests. Study the specific caller or RPM resource definitions that populate `resource` and `buf`.
