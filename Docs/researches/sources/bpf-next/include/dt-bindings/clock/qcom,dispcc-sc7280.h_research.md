# Research: sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sc7280.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sc7280.h`
Purpose: SC7280 DISP_CC binding with both DP and eDP paths, MDP/rotator/RSCC/sleep/XO clocks, and one power domain. Important symbols show a richer output pipeline: `MDSS_DP_*`, `MDSS_EDP_*`, `BYTE0`, `PCLK0`, and `VSYNC`. Integration: shared ABI for SC7280 display driver and DTS. Risk/study note: unlike some older Qualcomm files, the power-domain name is `DISP_CC_MDSS_CORE_GDSC`, which is more explicit and helps avoid global-name collisions.
