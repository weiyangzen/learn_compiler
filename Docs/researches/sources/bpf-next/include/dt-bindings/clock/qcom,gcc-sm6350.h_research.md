# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm6350.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm6350.h`
- SM6350 GCC table for PCIe0, UFS PHY, USB3 primary, NPU, QUPV3 wrap0/1, SDCC1/2, display/video/GPU, and a compact reset/GDSC set.
- Notable entries are the UFS hardware-controlled clocks and distinct GPU/NPU main-div sources. DT authors need to distinguish PLL roots, source clocks, and leaf branches carefully; wrong IDs would silently select a valid but incorrect clock.
