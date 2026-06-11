# Research: sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8650-rpmh.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8650-rpmh.h`
Purpose: SM8650 successor binding for RPMh interconnect node IDs. It follows the same segmented local-enum pattern as SM8550 but adds/changes nodes like `MASTER_QUP_3`, `MASTER_UBWC_P`, `MASTER_APSS_NOC`, `SLAVE_SERVICE_CNOC_CFG`, and simplified LLCC/MNOC topology. Integration is the same Qualcomm ICC DT path. Risks/study notes: same symbol families exist across SoCs but are not portable, and service/config nodes are easy to mismatch because numbering is segment-local.
