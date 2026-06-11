# Research: sources/bpf-next/include/dt-bindings/clock/qcom,glymur-tcsr.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,glymur-tcsr.h`
- Minimal TCSR clockref binding for Glymur, exporting enable IDs for EDP, PCIe, USB2, USB3, and USB4 reference clocks.
- Integration role is straightforward: DT nodes can request/refcount these reference enables via the TCSR clock provider. Risk is low, but the small table makes renumbering particularly ABI-visible.
