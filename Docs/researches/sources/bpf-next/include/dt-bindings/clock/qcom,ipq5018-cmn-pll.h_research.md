# Research: sources/bpf-next/include/dt-bindings/clock/qcom,ipq5018-cmn-pll.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq5018-cmn-pll.h`
- Equivalent CMN PLL header for IPQ5018 with only core, XO, sleep, and Ethernet 50 MHz outputs.
- Very small and purpose-built; there are no resets or domains. Study note: platform prefixing (`IPQ5018_*`) avoids collisions when several PLL headers are included together.
