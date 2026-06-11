# Research: sources/bpf-next/include/dt-bindings/reset/mt8195-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt8195-resets.h`
Purpose: MT8195 reset IDs for `TOPRGU`, `INFRA`, and the large `VDOSYS1` display/video output subsystem. Important symbols are the many `MT8195_VDOSYS1_SW0/1_RST_B_*` constants spanning multiple software reset banks. Dependencies/integration: DT ABI for top reset generation and display pipeline block resets. Risks/study notes: `TOPRGU_SW_RST_NUM` is `16` despite named IDs up to `23`, so it likely means number of top-level resettable groups, not numeric ceiling; that mismatch is worth verifying in driver code during deeper study.
