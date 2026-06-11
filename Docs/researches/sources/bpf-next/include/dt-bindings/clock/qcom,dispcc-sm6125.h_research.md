# Research: sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm6125.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm6125.h`
Purpose: SM6125 DISP_CC binding for a smaller MDSS/DP configuration. It exposes one PLL, MDSS byte/DP/esc/mdp/pclk/rot/vsync/XO clocks, one core reset, and `MDSS_GDSC`. Integration: used by display nodes for clock lookup only; no RSCC reset/power split appears here. Risk/study note: missing divider-clock IDs seen on related SoCs means driver code must not assume one common table layout across chips.
