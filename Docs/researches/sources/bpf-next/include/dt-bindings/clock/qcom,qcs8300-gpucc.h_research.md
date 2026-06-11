# Research: sources/bpf-next/include/dt-bindings/clock/qcom,qcs8300-gpucc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,qcs8300-gpucc.h`
Purpose: QCS8300 GPU CC extension header. It includes `qcom,sa8775p-gpucc.h` and appends two new accumulator-shift clock IDs for CX and GX, so the design is explicit header reuse with additive ABI. Risk: because the new values assume the inherited numbering ends at 22, any base-header renumber would be catastrophic.
