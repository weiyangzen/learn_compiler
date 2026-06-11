# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc7280.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc7280.h`
- GCC IDs for SC7280, notably dual PCIe, dual QUPV3 wrappers with eight serial engines each, UFS PHY, dual USB3, SDCC1/2/4, camera/display/video buses, and power/reset resources.
- It is a pure ABI map for DT and the SC7280 GCC driver. Main risks are the repeated PCIe lane-specific symbols and the large number of wrapper engine clocks, which make copy/paste DT mistakes likely.
