# Research: sources/bpf-next/drivers/clk/bcm/clk-bcm63268-timer.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-bcm63268-timer.c`
Purpose: combined timer-clock gate provider and reset controller for BCM63268 timer-related peripherals. Important symbols: `bcm63268_tclkrst_hw`, static `bcm63268_timer_clocks[]` table, reset helpers `bcm63268_timer_reset_*`, and `bcm63268_tclk_probe()`. Dependencies: one MMIO register block, `devm_clk_hw_register_gate()` with `CLK_GATE_BIG_ENDIAN`, `devm_of_clk_add_hw_provider()`, and reset-controller core. Integration/risk/study notes: reset assert/deassert flips bits inversely (`assert` clears bit), with mandatory post-toggle sleeps to let hardware settle; clock and reset share the same register and lock, so bit definitions in the DT binding must match both roles exactly.
