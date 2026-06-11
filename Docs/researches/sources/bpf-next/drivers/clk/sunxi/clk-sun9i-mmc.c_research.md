# Research: sources/bpf-next/drivers/clk/sunxi/clk-sun9i-mmc.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sun9i-mmc.c`
Provides a multi-output MMC config clock driver plus a reset controller, with one gate/reset pair per 32-bit register word at `SUN9I_MMC_WIDTH` spacing. `struct sun9i_mmc_clk_data` owns the mapped base, shared lock, parent clock/reset handles, onecell clock table, and `reset_controller_dev`; probe deasserts the upstream reset, registers each gate, publishes the OF clock provider, then registers reset ops that toggle `SUN9I_MMC_RESET_BIT` while temporarily enabling the parent clock. Visible risk: if one gate registration fails mid-loop, the code jumps to `err_clk_register` and asserts reset, but does not unregister any earlier clocks already created.
