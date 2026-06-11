# Research: sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-gxclkctl.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-gxclkctl.h`
- Tiny GX_CLKCTL binding exposing only two power-domain IDs: `GX_GDSC` and `GX_SLICE_GDSC`.
- Its whole role is DT `power-domains` lookup for a GPU slice controller. Because there are no clocks or resets, namespace separation is simple but critical.
