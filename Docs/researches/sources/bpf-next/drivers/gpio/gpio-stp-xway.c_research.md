# Research: sources/bpf-next/drivers/gpio/gpio-stp-xway.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-stp-xway.c`
- Purpose: GPIO driver for Lantiq XWAY STP serial-to-parallel hardware, exposing cascaded shift-register outputs as a `gpio_chip`.
- Important symbols/config: `struct xway_stp`, STP register macros, `xway_stp_hw_init()`, DT properties `lantiq,shadow`, `lantiq,groups`, `lantiq,dsl`, `lantiq,phy{1..4}`, `lantiq,rising`. `groups` controls `ngpio` via `fls(groups) * 8`.
- Dependencies/integration: platform driver with OF match `lantiq,gpio-stp-xway`, clock enable via `devm_clk_get_enabled()`, SoC-specific behavior gated by `of_machine_is_compatible()`.
- Risks/study notes: hardware-owned DSL/PHY bits are masked out through `reserved`; `get()` reads hardware register state rather than `shadow`; software update (`XWAY_STP_CON_SWU`) is only triggered when no hardware-reserved bits are present.
