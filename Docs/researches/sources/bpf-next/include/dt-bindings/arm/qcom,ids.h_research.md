# Research: sources/bpf-next/include/dt-bindings/arm/qcom,ids.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/arm/qcom,ids.h`
Qualcomm SoC/board ID catalog used by older DTS, bootloaders, and `socinfo`, plus the `QCOM_BOARD_ID()` packing macro. It is effectively an ABI constant table rather than executable code, integrating across firmware, DT, and drivers; the main risks are typo-prone manual maintenance and the fact that values are externally consumed, so changes must preserve established numbers.
