# Research: sources/bpf-next/include/dt-bindings/clock/qcom,camcc-sc7280.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,camcc-sc7280.h`
Purpose: SC7280 CAM_CC binding, broader than SC7180 with more PLL outputs, five CSIPHY timers, three IFE blocks, two IFE-lite blocks, six MCLKs, sleep/XO clocks, and six GDSCs. Integration is the same Qualcomm camera pattern: flat numeric IDs consumed by CAM_CC and camera nodes. Risk/study note: many names differ only by instance number, so array-order mistakes are easy; this file omits resets, unlike some other CAM_CC headers.
