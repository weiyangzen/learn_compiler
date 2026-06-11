# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm6125.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm6125.h`
- Large SM6125 GCC ABI header with extensive camera pipeline clocks (CCI/CPP/CSI/CSIPHY/JPEG/VFE), QUPV3 wrap0/1, SDCC, UFS PHY, USB3, display/GPU/video, and minimal resets.
- This is heavily camera-oriented, so dependencies are strongest with DT nodes for CAMSS sub-blocks. Risk comes from many near-duplicate CSI/IFE/VFE symbols and multiple independent power-domain namespaces in the same SoC family.
