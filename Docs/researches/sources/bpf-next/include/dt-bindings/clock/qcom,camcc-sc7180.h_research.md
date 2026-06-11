# Research: sources/bpf-next/include/dt-bindings/clock/qcom,camcc-sc7180.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,camcc-sc7180.h`
Purpose: camera clock-controller binding for SC7180. It defines clock IDs for PLLs, bus clocks, CSI/CSIPHY timers, ICP, IFE/IPE/BPS/JPEG/LRME/MCLK blocks, plus separate power-domain (`*_GDSC`) and reset (`*_BCR`) IDs. Integration: camera DTS nodes and CAM_CC driver tables share this ABI. Risk/study note: there are three parallel namespaces in one file; consumers must know whether a specifier expects a clock, reset, or power-domain index.
