# Research: sources/bpf-next/include/dt-bindings/clock/qcom,glymur-gcc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,glymur-gcc.h`
- Very large Glymur GCC clock map covering PCIe 0-6, USB2/USB3/USB4 families, UFS PHY, AV1E/EVA, display/camera/video/GPU buses, QUPV3 OOB plus wrapper clocks, and more.
- This excerpt contains only clocks, so resets/GDSCs likely live elsewhere or are not yet exposed here. Risks are high: many transport controllers share the same naming template, and several pipe/div/refclk variants differ only by a suffix.
