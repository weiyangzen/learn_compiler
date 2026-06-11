# Research: sources/bpf-next/include/dt-bindings/clock/qcom,nord-tcsrcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,nord-tcsrcc.h`
Purpose: simple Nord TCSR clock-reference enable binding. It exposes enable bits for DP RX/TX, PCIe, UFS, USB2/USB3, and SGMII reference clocks, likely consumed as gate-like clocks rather than rate-programmable roots. Study note: this file is purely reference-enable ABI; there are no resets or power domains.
