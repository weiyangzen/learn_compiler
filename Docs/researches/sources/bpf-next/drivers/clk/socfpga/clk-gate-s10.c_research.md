# Research: sources/bpf-next/drivers/clk/socfpga/clk-gate-s10.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-gate-s10.c`
Provides reusable gate-clock constructors for Stratix10, Agilex, and Agilex5. Important pieces are rate recalculation helpers, special `get_parent` logic that inspects bypass registers and EMAC boot-clock override bits, separate ops for normal vs Agilex bypass layout and debug clocks, and constructors `s10_register_gate()`, `agilex_register_gate()`, `agilex5_register_gate()`. It integrates as a backend called by SoC descriptor files rather than by DT parsing directly. Main risks are name-based behavior switches (`"cs_pdbg_clk"`, EMAC clock names) and use of shared mutable `gateclk_ops.enable/disable`.
