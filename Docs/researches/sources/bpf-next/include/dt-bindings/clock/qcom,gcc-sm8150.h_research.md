# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8150.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8150.h`
- SM8150 flagship GCC binding with EMAC, NPU, PCIe0/1, UFS card/UFS PHY plus HW_CTL variants, USB3 primary/secondary, QUPV3 wrap0/1/2, TSIF, and resets/GDSCs.
- It is an ABI-heavy “kitchen sink” header. Study notes: split by transport/storage/media subsystems, and pay special attention to paired card-vs-phy UFS resources and duplicated PCIe controller patterns.
