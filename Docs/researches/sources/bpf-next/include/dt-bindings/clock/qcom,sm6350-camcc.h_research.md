# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm6350-camcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm6350-camcc.h`
Purpose: SM6350 camera CC binding. It defines PLLs, BPS/IFE/IFE_LITE/IPE/JPEG/LRME/ICP/CCI/CSIPHY/MCLK resources and GDSCs, but no reset section is visible in this header. Risk: because only clocks/GDSCs are exported here, reset handling must be checked in the provider or another binding.
