# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc8180x.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc8180x.h`
- Large flagship-class GCC binding for SC8180X: four PCIe controllers, multiple USB3 controllers, UFS card/UFS PHY/UFS card 2, three QUPV3 wrappers, EMAC, NPU, TSIF, SDCC, and extensive resets/GDSCs.
- Dependencies are purely structural: DT and the matching clock controller must agree on every index. Risks are high due to similarly repeated PCIe/UFS groups and the coexistence of “HW_CTL” clocks with ordinary branch clocks.
