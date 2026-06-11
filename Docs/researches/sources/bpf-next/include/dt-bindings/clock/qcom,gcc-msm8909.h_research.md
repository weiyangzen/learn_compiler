# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8909.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8909.h`
Purpose: MSM8909 GCC binding that separates PLLs, RCGs, voteable clocks, branches, resets, and power domains. Important blocks are BLSP, CAMSS, MDSS, Oxili GPU, SDCC, USB HS, Venus, and Ultaudio. Integration: newer than the earliest Qualcomm headers, it gives clearer subgrouping for driver array construction. Risk/study note: the same functional block appears in several categories (`*_CLK_SRC`, vote clocks, branches), so consumer nodes should usually bind only the branch IDs.
