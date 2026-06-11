# Research: sources/bpf-next/include/dt-bindings/clock/qcom,q6sstopcc-qcs404.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,q6sstopcc-qcs404.h`
Purpose: QCS404 Q6SS top clock binding for the DSP/LCC subsystem. It defines a tiny set of LCC and TCSR clock IDs plus one reset, making it a narrow ABI around Q6SS bus/TCM/AXI access. Risk: the reset value starts at `1`, so consumers must not assume zero-based contiguous numbering.
