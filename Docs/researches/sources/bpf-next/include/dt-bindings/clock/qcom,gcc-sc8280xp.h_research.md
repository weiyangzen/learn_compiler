# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc8280xp.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sc8280xp.h`
- SC8280XP/Direwolf GCC ABI header with very broad coverage: multiple PCIe complexes, USB3 MP/prim/sec plus USB4 blocks, UFS card and PHY, triple QUPV3 wrappers, dual EMACs, display/video/camera fabrics, resets, and GDSCs.
- The include guard uses the codename (`...DIREWOLF_H`), which is easy to miss during refactors. This file is especially ABI-sensitive because it mixes many similar pipe/aux/refclk entries and numerous hardware-controlled UFS clocks.
