# Research: sources/bpf-next/drivers/clk/renesas/clk-div6.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/renesas/clk-div6.c`
Purpose: generic Renesas DIV6 clock implementation supporting enable/disable, divisor programming, parent selection, rate determination, and optional resume restoration.

- Important symbols: `struct div6_clock`; `cpg_div6_clock_ops`; `cpg_div6_register()` as the exported registration helper; `cpg_div6_clock_notifier_call()` restores state on `PM_EVENT_RESUME`.
- Dependencies: CCF core APIs, raw notifier chains, OF mapping/provider APIs, `clk-div6.h`.
- Integration role: reusable building block for SoC drivers exposing DIV6 clocks either via explicit registration or direct `CLK_OF_DECLARE`.
- Risks: resume notifier explicitly does not restore parent selection for multi-parent clocks; `cpg_div6_register()` compacts parent arrays in place, mutating the caller’s `parent_names`; direct `readl`/`writel` access assumes MMIO side effects are simple.
- Study notes: the rate-selection logic is richer than many legacy drivers here, iterating parents and divisor ranges to satisfy `clk_rate_request`.
