# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8250.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-sm8250.h`
- SM8250 GCC header for three PCIe controllers, UFS card/UFS PHY, USB3 primary/secondary, NPU, QUPV3 wrap0/1/2, SDCC2/4, TSIF, and related resets/power domains.
- Notable symbols include several `*_CLKREF_EN` gates and repeated PCIe instance templates. Risk is mostly human error from the repetitive index blocks, especially when copying DT snippets across controller instances.
