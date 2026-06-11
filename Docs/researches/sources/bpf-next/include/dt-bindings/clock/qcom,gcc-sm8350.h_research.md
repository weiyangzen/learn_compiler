# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8350.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8350.h`
- SM8350 GCC binding separates a small “HW clocks” section from the main GCC clock IDs; then adds PCIe0/1, UFS card/PHY, USB3 primary/secondary, QUPV3 wrap0/1/2, and resets/GDSCs.
- The dual-layer model is the main study point: hardware-observed pipe/symbol clocks sit alongside logical GCC branch clocks. Consumers must preserve both numbering and namespace intent; mixing them would break driver expectations.
