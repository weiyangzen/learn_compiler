# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun9i-a80-de.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun9i-a80-de.c`
Purpose: standalone CCU block for the A80 display engine subdomain, separate from the top-level CCU. Important symbols/config: gate clocks for FE/BE/IEP/merge, DRAM gates, bus gates, divider clocks (`fe*_div`, `be*_div`), reset map, and `sun9i_a80_de_clk_probe()` which enables the bus clock and deasserts a shared reset before registering clocks. Dependencies/integration: depends on external `"bus"` clock and an exclusive reset control, then hands the register range to `devm_sunxi_ccu_probe`. Risks/study notes: probe sequencing matters because register access is invalid until bus clock is on and reset is deasserted; cleanup paths explicitly reassert reset and disable the bus clock on failure.
