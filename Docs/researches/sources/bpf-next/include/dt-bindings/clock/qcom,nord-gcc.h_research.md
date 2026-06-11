# Research: sources/bpf-next/include/dt-bindings/clock/qcom,nord-gcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,nord-gcc.h`
Purpose: Nord GCC binding focused on PCIe-heavy infrastructure plus QUP, PDM, GPLL, and a few generic clocks. It provides separate clock, reset, and power-domain IDs for four PCIe instances and a PCIe NOC, so DTS can model complex host fabric bring-up. Risk: instance letters A-D must be matched exactly across aux/pipe/PHY/reset/GDSC IDs.
