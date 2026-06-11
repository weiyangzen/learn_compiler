# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdx65.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdx65.h`
- Updated SDX65 GCC header with BLSP1, PCIe, SDCC1, PDM, SPMI fetcher, USB3, and corresponding resets plus two power domains.
- Compared with SDX55 it adds sleep/clkref/postdiv style controls and uses continuous numbering from zero. Risks are mostly around PCIe pipe/aux/rchg distinctions and the separate reset namespace.
