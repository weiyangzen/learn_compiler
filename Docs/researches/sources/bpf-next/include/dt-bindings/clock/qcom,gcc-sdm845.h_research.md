# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdm845.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdm845.h`
- SDM845 GCC clock index header covering PCIe0/1, UFS card and PHY, USB3 primary/secondary, QUPV3 wrap0/1, TSIF, SDCC1/2/4, voltage-sensor controls, and resets/GDSCs.
- Important for DT because later-added symbols extend the table rather than reshaping it. Risks come from mixed-generation content in one file, especially appended SDCC1/VS control entries after the main block.
