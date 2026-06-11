# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdm660.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sdm660.h`
- Legacy SDM660 GCC binding for BLSP1/2, UFS, USB2/3, QSPI, SDCC1/2, GPU/MMSS/MSS fabric clocks, plus a small GDSC/reset set.
- It serves the usual DT-to-driver numeric contract. Study notes: older Qualcomm naming uses fewer comments and flatter grouping, so separate “source” macros from leaf clocks before tracing a path; risks are highest around UFS HW_CTL variants and similarly named USB master/mock UTMI clocks.
