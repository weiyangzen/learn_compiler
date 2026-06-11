# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8994.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8994.h`
Purpose: MSM8994 GCC binding focused on BLSP, PCIe, SDCC, USB3, UFS, TSIF, and a handful of shared clocks/GDSCs/resets. Integration: DTS consumers use it for global peripheral clocks while power domains expose `PCIE_*`, `USB30`, and `UFS` GDSCs. Risk/study note: this file is much smaller than later 8996-era GCC headers; it primarily exposes externally relevant clocks, not the full internal fabric map.
