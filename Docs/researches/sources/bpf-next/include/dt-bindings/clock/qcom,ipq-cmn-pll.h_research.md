# Research: sources/bpf-next/include/dt-bindings/clock/qcom,ipq-cmn-pll.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq-cmn-pll.h`
- Tiny CMN PLL binding for IPQ9574, exporting a core PLL clock and derived XO/sleep/PCS/NSS/PPE/Ethernet outputs.
- Integration role is to let DT reference common PLL outputs as ordinary clocks. Risk is minimal, but these low-cardinality files make numeric stability especially important.
