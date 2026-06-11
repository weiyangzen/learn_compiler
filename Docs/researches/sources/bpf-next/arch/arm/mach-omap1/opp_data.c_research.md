# Research: sources/bpf-next/arch/arm/mach-omap1/opp_data.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/opp_data.c`
Purpose: provides the static OMAP1 MPU/DPLL operating-point table. Important symbols: `omap1_rate_table[]`, entries with `rate`, `xtal`, `pll_rate`, `ckctl_val`, `dpllctl_val`, and family flags like `CK_16XX`. Dependencies/integration: consumed by clock-rate selection code, including SRAM-assisted clock reprogramming. Risks/study notes: table is effectively hardware policy data; comments note CKCTL bit ordering differs from comment ordering, which is easy to misread.
