# Research: sources/bpf-next/include/dt-bindings/mfd/qcom-rpm.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mfd/qcom-rpm.h`
Purpose: Qualcomm RPM resource IDs and regulator force-mode enums. Important symbols: the large `QCOM_RPM_*` resource table for clocks, fabrics, regulators, switches, and corners, plus `QCOM_RPM_FORCE_MODE_*`. Dependencies/integration: used by DT and RPM/RPM-regulator drivers to address firmware-managed resources. Risks/study notes: resource IDs are firmware ABI, not driver-local enums; mixing resource IDs with force-mode values would be an easy integration bug because both are raw integers.
