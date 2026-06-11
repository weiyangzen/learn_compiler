# Research: sources/bpf-next/drivers/clk/ingenic/tcu.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/tcu.c`
- TCU clock provider for timer channels, watchdog, and OST; key symbols are `ingenic_soc_info`, `ingenic_tcu_clk_info`, per-channel `clk_ops`, static parent set `{pclk, rtc, ext}`, `ingenic_tcu_probe()`, and syscore PM hooks that suspend/resume the upstream TCU clock.
- Integration role is separate from the main CGU: it consumes a syscon/regmap-backed TCU block, optionally enables a parent `tcu` clock from DT, registers up to 10 clocks via `of_clk_add_hw_provider`, and uses per-SoC capability flags; risks are the singleton `ingenic_tcu`, temporary ungating to access timer registers, and legacy DT compatibility paths that may boot only with workarounds if the `tcu` parent clock is missing.
