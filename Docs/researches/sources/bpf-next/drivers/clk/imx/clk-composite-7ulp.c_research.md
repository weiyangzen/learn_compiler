# Research: sources/bpf-next/drivers/clk/imx/clk-composite-7ulp.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-composite-7ulp.c`
Purpose: composite-clock constructor for i.MX7ULP/i.MX8ULP PCC slices, optionally assembling mux, fractional divider, and gate around a single register. It also includes a special gate enable path (`pcc_gate_enable`) that ungates then releases software reset.
Dependencies/integration: uses `clk_fractional_divider_ops`, `clk_mux_ops`, `clk_gate_ops`, and `imx_ccm_lock`; exported `imx8ulp_clk_hw_composite()` is public, while the 7ULP variant is local helper style.
Risks/study notes: the function returns `NULL` when the PCC presence bit (`PCG_PR_MASK`) is clear, not an error pointer, so callers must treat absence distinctly. It forcibly clears gate state during registration to synchronize software/hardware assumptions.
