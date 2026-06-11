# Research: sources/bpf-next/drivers/clk/actions/Kconfig

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/Kconfig`
Actions Semi OWL-family clock driver Kconfig. `CLK_ACTIONS` enables the shared Actions clock code, selects `REGMAP_MMIO` and `RESET_CONTROLLER`, and the SoC-specific booleans (`CLK_OWL_S500`, `CLK_OWL_S700`, `CLK_OWL_S900`) layer per-chip clock tables on top. Integration role is clean separation between common OWL primitives and chip descriptions. Risk/study note: SoC symbols default on for `ARCH_ACTIONS`, so board enablement likely pulls in a full CMU description automatically.
