# Research: sources/bpf-next/include/dt-bindings/reset/mt7986-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt7986-resets.h`
Purpose: Reset IDs for MT7986 split across `INFRACFG`, `TOPRGU`, and `ETHSYS`. Important symbols include explicit domain sizes via `*_SW_RST_NUM`, which act as count/upper-bound metadata alongside reset bit IDs. Dependencies/integration: consumed by MT7986 DTS and reset driver code selecting the correct register bank. Risks/study notes: IDs are sparse and domain-specific; the `*_SW_RST_NUM` values are part of ABI expectations and should not be confused with valid reset lines.
