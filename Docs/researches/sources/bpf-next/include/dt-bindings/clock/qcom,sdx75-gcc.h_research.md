# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sdx75-gcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sdx75-gcc.h`
Purpose: SDX75 GCC binding. It is centered on connectivity I/O: EMAC0/1, multiple PCIe controllers, USB3, QUP, SDCC, and reference-clock enables, plus resets and power domains for those blocks. Study note: many EMAC clocks are media-specific (`RGMII`, `RPCS`, `XGXS`, `SGMIIPHY`), so DTS must match physical link mode precisely.
