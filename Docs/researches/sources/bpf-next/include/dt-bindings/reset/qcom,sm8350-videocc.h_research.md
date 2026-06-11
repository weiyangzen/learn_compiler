# Research: sources/bpf-next/include/dt-bindings/reset/qcom,sm8350-videocc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,sm8350-videocc.h`
Purpose: VideoCC reset IDs for SM8350 CVP/MVS video engines. Important symbols split interface, MVS0/MVS1, and companion clock/reset paths. Dependencies/integration: small dedicated provider for video reset lines. Risks/study notes: `*_CLK_ARES` indicates clock-side areset, not just engine hard reset, which matters for sequencing.
