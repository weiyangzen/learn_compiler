# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm8150.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm8150.h`
- SM8150 GPU_CC header for AHB/APB/GMU/CXO/GX GMU/PLL1 clocks, six reset lines, and CX/GX GDSCs.
- It acts as the stable DT ABI for the GPU control block. Risks are low if kept namespace-separated, but the `GFX3D_AON`, `SPDM`, and `GX` reset names deserve careful matching to driver expectations.
