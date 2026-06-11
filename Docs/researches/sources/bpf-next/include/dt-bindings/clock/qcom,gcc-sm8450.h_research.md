# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8450.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8450.h`
- SM8450 GCC ABI file with HW clocks plus branch clocks for PCIe0/1, UFS PHY, USB3 primary, QUPV3 wrap0/1/2, SDCC2/4, display/video, and resets/GDSCs.
- It also appends SM8475-specific clock IDs, showing ABI reuse across close derivatives. Main risks are assuming the file is SM8450-only and overlooking the mixed root/source/leaf/hw-clock categories.
