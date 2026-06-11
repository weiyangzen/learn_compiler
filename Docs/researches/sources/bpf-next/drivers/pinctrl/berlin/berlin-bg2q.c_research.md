# Research: sources/bpf-next/drivers/pinctrl/berlin/berlin-bg2q.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/berlin/berlin-bg2q.c`
Purpose: SoC data driver for Marvell Berlin BG2Q. Important symbols: extensive `berlin2q_soc_pinctrl_groups[]` and `berlin2q_sysmgr_pinctrl_groups[]` enumerate mux values for NAND/MMC, debug, A/V, camera, transport stream, and system-manager pins; duplicate function names on same muxval are again used to make DT subnodes composable. Dependencies/integration: same `berlin_pinctrl_probe()` shared backend and `berlin.h` data macros. Risks: very wide mux fanout per group increases chance of DT misselection; semantics of modes such as debug/PHY outputs are documented only by names/comments, not enforced. Study notes: this is the richest Berlin table in the subset and a good reference for how the core handles many-to-many group/function relationships.
