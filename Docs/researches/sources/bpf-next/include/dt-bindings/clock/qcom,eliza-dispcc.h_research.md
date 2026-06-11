# Research: sources/bpf-next/include/dt-bindings/clock/qcom,eliza-dispcc.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,eliza-dispcc.h`
Purpose: Eliza platform DISP_CC binding with a very broad display fabric: multiple PLLs, ESYNC clocks, four DPTX pipelines, HDMI clocks, MDP/RSCC/PCLK/VSYNC clocks, sleep/XO/OSC clocks, and two MDSS GDSCs. Integration: this is the display-facing ABI for a high-end Qualcomm display subsystem with DP, HDMI, and multi-pipe support. Risk/study note: a large number of similarly patterned DPTX symbols makes automated diffing against the driver worthwhile; core and `INT2` resets/GDSCs indicate multiple power islands.
