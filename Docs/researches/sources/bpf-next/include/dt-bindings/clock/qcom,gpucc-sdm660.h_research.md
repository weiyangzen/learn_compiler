# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sdm660.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sdm660.h`
- SDM660 GPU_CC binding with two GPU PLLs, GFX3D/RBCPR/RBBMTIMER clocks, CX/GX GDSCs, and four resets.
- This older header uses short, hardware-centric names and a small resource set. The main risk is assuming one-to-one correspondence with later `GPU_CC_*` naming schemes; it is structurally similar but not nomenclature-compatible.
