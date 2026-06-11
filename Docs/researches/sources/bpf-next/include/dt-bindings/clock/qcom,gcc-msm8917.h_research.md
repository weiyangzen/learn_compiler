# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8917.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8917.h`
Purpose: MSM8917/MSM8937-family GCC binding with clocks, a small reset block, and GDSCs. Important symbols cover BLSP1/2, CAMSS with up to CSI2/VFE1, MDSS, Oxili, Venus, SDCC, USB HS, plus MSM8937-specific extra display and BLSP clocks appended at the end. Integration: one header serves baseline MSM8917 and extended MSM8937 variants. Risk/study note: the appended variant-specific IDs make SoC matching important; code must not assume every constant exists on every derivative.
