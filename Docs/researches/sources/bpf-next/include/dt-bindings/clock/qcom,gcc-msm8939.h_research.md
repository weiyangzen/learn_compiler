# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8939.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8939.h`
Purpose: MSM8939 GCC binding, structurally close to MSM8916 but with added GPLLs, second display byte/pclk paths, USB FS clocks, CSI2, and split Venus core GDSCs. Integration: provides clock and power-domain IDs for camera/display/multimedia/peripheral nodes. Risk/study note: several blocks gained second instances relative to 8916, so comparing the two headers is a good way to understand the SoC delta.
