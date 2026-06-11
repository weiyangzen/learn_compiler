# Research: sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8550-rpmh.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8550-rpmh.h`
Purpose: DT binding IDs for SM8550 RPMh interconnect nodes. Important symbols are zero-based `MASTER_*`/`SLAVE_*` enums grouped by fabric segment (`A1NOC`, `A2NOC`, `QUP_CORE`, `CNOC`, `GEM_NOC`, `LPASS`, `LLCC`, `MNOC`, `PCIE_ANOC`, `SNOC`); numbering restarts per segment, so IDs are local to the provider/driver table, not globally unique. No includes; consumed by Qualcomm interconnect DTs/drivers. Risks/study notes: many near-duplicate names and DISP/CAM_IFE variants make copy/paste errors easy, and these values are binding ABI.
