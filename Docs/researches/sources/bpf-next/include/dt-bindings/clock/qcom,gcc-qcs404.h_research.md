# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-qcs404.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-qcs404.h`
- QCS404 GCC ABI header covering BLSP1/2 serial blocks, EMAC, MDSS/display, Oxili GPU, PCIe, USB2/3, SDCC, crypto/CDSP-related clocks, resets, and two GDSCs.
- Important symbols are split across peripheral, display, Ethernet, and PCIe/USB islands. Risks are legacy flat numbering and adjacent source/branch clock names that are easy to confuse during DT authoring.
