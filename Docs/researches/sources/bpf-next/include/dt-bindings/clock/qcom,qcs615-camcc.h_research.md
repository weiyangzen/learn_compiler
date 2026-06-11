# Research: sources/bpf-next/include/dt-bindings/clock/qcom,qcs615-camcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,qcs615-camcc.h`
Purpose: QCS615 camera CC binding. It defines clocks for BPS/IFE/IPE/JPEG/LRME/ICP/CCI/CSIPHY/MCLK plus resets and GDSCs, representing a more modern dedicated camera CC split. Risk: `IFE_*`, `IFE_LITE`, and `IPE_0` have both bus and functional clocks; DTS must request the right layer.
