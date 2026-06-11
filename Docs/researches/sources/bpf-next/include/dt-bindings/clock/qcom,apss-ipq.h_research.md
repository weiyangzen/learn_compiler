# Research: sources/bpf-next/include/dt-bindings/clock/qcom,apss-ipq.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,apss-ipq.h`
Purpose: Qualcomm APSS/IPQ6018 CPU-cluster clock IDs. It exposes a tiny namespace for alias/core clocks and PLL sources: `APCS_ALIAS0_*`, `APSS_PLL_EARLY`, `APSS_SILVER_*`, and `L3_*`. Integration: DTS and APSS clock drivers use these IDs for CPU and L3 clock voting/config. Risk/study note: this is a narrow provider-specific ABI, so the distinction between source clocks and post-branch core clocks is the main thing to study.
