# Research: sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sdm845.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sdm845.h`
Purpose: SDM845 display clock binding. It covers MDSS AHB/AXI, dual byte/esc/pclk, DP aux/crypto/link/pixel, rotator/RSCC/vsync, one PLL, one reset, and one GDSC. Integration follows the standard Qualcomm DISP_CC pattern. Risk/study note: compared with later chips there is no explicit sleep/XO clock exposure, so driver expectations should stay SoC-specific.
