# Research: sources/bpf-next/include/dt-bindings/clock/qcom,ipq5332-gcc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq5332-gcc.h`
- Large IPQ5332 GCC header combining clocks with a very extensive reset/ARES table. It covers BLSP1, CE, NSS, multiple PCIe3 variants, QPIC, SDCC1, USB0, LPASS, QDSS, UNIPHY, and system fabrics.
- The reset namespace is unusually rich and includes both block resets and clock-domain ARES controls. Numeric gaps in the clock block look intentional/reserved; do not compact or reorder them during backports.
