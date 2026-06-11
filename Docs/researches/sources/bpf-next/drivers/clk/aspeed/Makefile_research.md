# Research: sources/bpf-next/drivers/clk/aspeed/Makefile

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/aspeed/Makefile`
Build manifest for Aspeed clock drivers. `clk-aspeed.o` covers AST2400/2500 shared logic, `clk-ast2600.o` is tied to `CONFIG_MACH_ASPEED_G6`, and `clk-ast2700.o` is tied to `CONFIG_COMMON_CLK_AST2700`. Integration role is straightforward mapping from SoC generation symbols to implementation files. Study note: AST2600 support is separated from the older shared file despite reusing some header types.
