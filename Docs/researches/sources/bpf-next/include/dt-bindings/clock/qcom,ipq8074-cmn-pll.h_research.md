# Research: sources/bpf-next/include/dt-bindings/clock/qcom,ipq8074-cmn-pll.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq8074-cmn-pll.h`
- Same compact CMN PLL pattern as IPQ6018: core clock plus bias PLL outputs for CC and NSS NOC.
- Integration is simple and narrow. Study note: these “bias PLL” headers are easy to overlook, but they are distinct providers from the main GCC.
