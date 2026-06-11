# Research: sources/bpf-next/drivers/clk/sunxi/clk-sun8i-apb0.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sun8i-apb0.c`
Supports the A23 APB0 clock in both early-init (`CLK_OF_DECLARE_DRIVER`) and platform-driver form, sharing `sun8i_a23_apb0_register()` as the common registration path. The clock itself is a standard 2-bit divider created by `clk_register_divider()`, sourced from DT parent 0 and optionally named by `clock-output-names`. Important integration detail: the early-init path explicitly tolerates `-EINVAL` from `of_io_request_and_map()` for MFD-instantiated nodes; this file exists to make the same hardware reachable from either pure DT clock init or later platform probing.
