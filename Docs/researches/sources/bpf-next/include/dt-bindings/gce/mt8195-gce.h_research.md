# Research: sources/bpf-next/include/dt-bindings/gce/mt8195-gce.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/gce/mt8195-gce.h`
Purpose: very large MT8195 GCE binding that adds GPRs and event IDs across image pipelines, TRAW/WPE/IPE, VPP0/VPP1, VDO0/VDO1 display paths, camera, VDEC/VENC, DP TX, and output pins. Important symbols include `CMDQ_NO_TIMEOUT`, `GCE_CPR_COUNT`, `SUBSYS_*`, `GCE_GPR_R00..R15`, and a huge `CMDQ_EVENT_*` namespace up to `CMDQ_MAX_HW_EVENT 1019`. Dependencies/integration: this header is effectively the event ABI for complex multi-pipeline CMDQ programming on MT8195. Risks/study notes: event space is large and block-specific; similar prefixes (`VPP0`, `VPP1`, `VDO0`, `VDO1`) hide distinct semantics, so event selection errors are easy during driver bring-up.
