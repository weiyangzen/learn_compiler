# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-msm8998.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-msm8998.h`
- Legacy MSM8998 GPU_CC ABI with GPUPLL0, GFX3D/RBCPR/RBBMTIMER/ISENSE sources and branches, four resets, and CX/GX GDSCs.
- GDSC numbering starts at `1`, not `0`, which is a visible quirk. That makes this file worth extra caution when comparing against newer GPU_CC headers that do start at zero.
