# Research: sources/bpf-next/include/dt-bindings/clock/qcom,qcs8300-camcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,qcs8300-camcc.h`
Purpose: QCS8300 camera CC binding extension. It includes `qcom,sa8775p-camcc.h` and adds exactly one new clock ID, `CAM_CC_TITAN_TOP_ACCU_SHIFT_CLK`, so its ABI is explicitly “SA8775P plus one.” Dependency risk is direct: if the base header changes numbering, this extension must remain consistent with the inherited namespace.
