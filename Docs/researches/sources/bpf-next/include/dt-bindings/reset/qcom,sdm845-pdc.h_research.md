# Research: sources/bpf-next/include/dt-bindings/reset/qcom,sdm845-pdc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,sdm845-pdc.h`
Purpose: PDC reset synchronizer IDs for SDM845. Important symbols are `*_SYNC_RESET` lines for apps, modem, GPU, display, WLAN, and other domains. Dependencies/integration: bound to the PDC reset controller rather than GCC/AOSS. Risks/study notes: semantic emphasis is synchronization/reset bridging between domains, so behavior is likely different from ordinary block reset pulsing.
