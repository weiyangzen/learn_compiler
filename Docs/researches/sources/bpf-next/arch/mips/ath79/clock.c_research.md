# Research: sources/bpf-next/arch/mips/ath79/clock.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/ath79/clock.c`
Purpose: clock-provider implementation for multiple ATH79/QCA MIPS SoC families, computing CPU/DDR/AHB/reference/MDIO clocks from PLL and bootstrap registers and exposing them through the common clock framework and DT.

Important symbols/configuration: `clks[]`/`clk_data` store the onecell provider; `ath79_set_clk()` and `ath79_set_ff_clk()` register fixed-rate and fixed-factor clocks; per-family init routines (`ar71xx_clocks_init`, `ar724x_clocks_init`, `ar933x_clocks_init`, `ar934x_clocks_init`, `qca953x_clocks_init`, `qca955x_clocks_init`, `qca956x_clocks_init`) decode different PLL layouts; `ath79_clocks_init_dt()` chooses the backend from compatible strings and registers the DT clock provider via `CLK_OF_DECLARE`.

Dependencies: Linux clk/OF frameworks, SoC reset/PLL register headers from `mach-ath79`, and helper `ath79_reset_rr()` from the unseen common code.

Integration role: early DT-driven clock tree setup for ATH79; downstream drivers consume named clocks like `"cpu"`, `"ahb"`, `"ref"`, and `"mdio"`.

Risks: PLL math is highly SoC-specific and packed with fractional-divider details; some rates are inferred from bootstrap strap pins and undocumented local PLL registers; error handling is limited to panics/logs during provider setup.

Study notes: the file is structured by SoC family. The most useful study path is to compare how later QCA parts moved from simple fixed-factor formulas to explicit fractional PLL reconstruction.
