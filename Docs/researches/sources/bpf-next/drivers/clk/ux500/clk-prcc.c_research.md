# Research: sources/bpf-next/drivers/clk/ux500/clk-prcc.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/ux500/clk-prcc.c`
Implements PRCC peripheral/kernel gate clocks by directly programming PRCC MMIO registers. `struct clk_prcc` stores mapped base, bitmask (`cg_sel`), and a software `is_enabled` flag; `clk_prcc_pclk_*` and `clk_prcc_kclk_*` write enable/disable registers and busy-wait on status for enables. `clk_reg_prcc()` is the common registrar used by `clk_reg_prcc_pclk()` and `clk_reg_prcc_kclk()`. Dependencies are generic clk provider APIs and raw `ioremap()`/`readl()`/`writel()`. Risks/study notes: `is_enabled` is initialized to `1` without reading hardware, disable paths do not poll for completion, there is no unregister/release path for the `ioremap()`, and all registration failures collapse to `-ENOMEM` even when the real cause differs.
