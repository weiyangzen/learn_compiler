# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm8350.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm8350.h`
- SM8350 GPU_CC exposes a richer internal topology: hub clocks/dividers, QDSS taps, freq-measure, GMU/GX/VSENSE, PLL0/1, resets, and CX/GX GDSCs.
- Study this as a modern GPU control/observability binding rather than only a render-clock list. The repeated internal support clocks are easy to ignore, but they are explicit ABI entries.
