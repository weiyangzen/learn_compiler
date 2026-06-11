# Research: sources/bpf-next/include/dt-bindings/reset/qcom,sar2130p-gpucc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,sar2130p-gpucc.h`
Purpose: Minimal GPUCC reset IDs for SAR2130P. Important symbols are `GPUCC_GPU_CC_GX_BCR`, `GPUCC_GPU_CC_ACD_BCR`, and `GPUCC_GPU_CC_GX_ACD_IROOT_BCR`. Dependencies/integration: used by the Qualcomm GPU clock/reset controller binding. Risks/study notes: tiny surface area implies most GPU sequencing is elsewhere; this file only names exposed resettable blocks.
