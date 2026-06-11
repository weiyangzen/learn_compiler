# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sar2130p-gpucc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sar2130p-gpucc.h`
Purpose: SAR2130P GPU CC binding. It is compact, with AHB/CRC/GMU/hub/memnoc/PLL/sleep clocks and two GDSCs, but no explicit reset section in this header. Study note: absence of reset IDs means GPU reset control likely lives elsewhere or is not DTS-exposed here.
