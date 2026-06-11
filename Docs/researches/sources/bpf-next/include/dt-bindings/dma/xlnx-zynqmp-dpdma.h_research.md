# Research: sources/bpf-next/include/dt-bindings/dma/xlnx-zynqmp-dpdma.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/dma/xlnx-zynqmp-dpdma.h`
Purpose: channel IDs for ZynqMP DisplayPort DMA. Important symbols are video planes `VIDEO0..2`, `GRAPHICS`, and audio channels `AUDIO0/1`. Dependencies/integration: display/audio pipeline DT nodes refer to these indices when binding to the DPDMA engine. Risks/study notes: fixed small namespace; channel meaning is pipeline-role-specific rather than generic DMA semantics.
