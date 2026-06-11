# Research: sources/bpf-next/drivers/clk/aspeed/Kconfig

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/aspeed/Kconfig`
Kconfig for Aspeed clock drivers. `COMMON_CLK_ASPEED` covers older BMC generations (AST2400/2500), selects `MFD_SYSCON` and `RESET_CONTROLLER`; `COMMON_CLK_AST2700` separately enables AST2700 support. Integration role is split by hardware generation, matching the later source layout. Study note: `clk-ast2600.c` is not toggled here directly; it is built from `CONFIG_MACH_ASPEED_G6`.
