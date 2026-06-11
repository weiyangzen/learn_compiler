# Research: sources/bpf-next/include/dt-bindings/interconnect/qcom,icc.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,icc.h`
Purpose: common Qualcomm ICC bucket/tag definitions; symbols: buckets `AMC/WAKE/SLEEP`, count `QCOM_ICC_NUM_BUCKETS`, and derived tags including `ACTIVE_ONLY` and `ALWAYS`; deps: none; role: shared policy flags for bandwidth requests across power states; risk/study note: tags are bitmasks derived from bucket indices, so bucket renumbering would be ABI-breaking.
