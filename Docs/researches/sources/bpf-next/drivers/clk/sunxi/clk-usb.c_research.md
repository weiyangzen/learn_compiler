# Research: sources/bpf-next/drivers/clk/sunxi/clk-usb.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-usb.c`
Implements a generic early-init USB clock gate and reset-controller helper shared across multiple sunxi SoCs through per-compatible `usb_clk_data` masks. `sunxi_usb_clk_setup()` maps one register, registers sparse gate clocks for all set bits in `clk_mask`, publishes them via a onecell provider, and optionally registers reset ops that can temporarily enable the parent clock when `reset_needs_clk` is set. Integration-wise this file bridges USB clock gates and reset bits exposed in the same register; visible risks are ignored return values from `of_clk_add_provider()`/`reset_controller_register()` and several early returns that skip explicit cleanup after mapping/allocation.
