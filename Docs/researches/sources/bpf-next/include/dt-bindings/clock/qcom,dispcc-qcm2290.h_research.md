# Research: sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-qcm2290.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-qcm2290.h`
Purpose: display clock-controller binding for QCM2290. It provides one PLL plus MDSS AHB/byte/esc/mdp/pclk/vsync/sleep/XO clocks, one GDSC (`MDSS_GDSC`), and one core reset. Integration: MDSS/display DTS nodes use these flat IDs with the DISP_CC provider. Risk/study note: small footprint implies a comparatively simple display pipeline; clocks are split into source, divider, and branch forms.
