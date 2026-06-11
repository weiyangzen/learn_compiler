# Research: sources/bpf-next/include/dt-bindings/clock/qcom,qcs8300-gcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,qcs8300-gcc.h`
Purpose: QCS8300 GCC binding for a large shared clock/reset/GDSC surface. It resembles the SA8775P/QCS-class top-level GCC split, covering camera/display/GPU/PCIe/UFS/USB/EMAC/QUP/SDCC/video clocks and associated resets/domains. Study note: the extra `CLKREF_EN` and pipediv symbols show that reference-clock enable lines are part of the exported ABI, not just internal glue.
