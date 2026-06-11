# Research: sources/bpf-next/drivers/memory/atmel-ebi.c

Source group: `group-002273-df6befc6695c`
Grouped report: `Docs/researches/groups/group-002273-df6befc6695c_research.md`

## `sources/bpf-next/drivers/memory/atmel-ebi.c`
Purpose: Atmel/Microchip External Bus Interface driver that interprets DT child nodes, configures SMC/HSMC chip-select timing/mode registers, and populates child platform devices.

Important symbols/configuration:
- Core structs: `atmel_ebi`, `atmel_ebi_dev`, `atmel_ebi_dev_config`, capability table `atmel_ebi_caps`.
- Per-SoC capability instances (`at91sam9260_ebi_caps`, `sama5d3_ebi_caps`, `sam9x60_ebi_caps`, etc.) define available chip-selects, EBICSA register info, and config/apply callbacks.
- DT timing translation tables/macros: `timings_xlate_table`, `ATMEL_SMC_*_XLATE`.
- Config parsing: `atmel_ebi_xslate_smc_timings`, `atmel_ebi_xslate_smc_config`.
- Runtime setup: `atmel_ebi_dev_setup`, `atmel_ebi_probe`, resume reapply in `atmel_ebi_resume`.
- Driver is registered builtin via `builtin_platform_driver_probe`.

Dependencies/integration:
- Depends on syscon/regmap, Atmel matrix/SMC/HSMC helpers, clocks, DT child enumeration, and `of_platform_populate`.
- Translates `atmel,smc-*` DT properties into `struct atmel_smc_cs_conf`, optionally clears generic EBI ownership bits in EBICSA when SMC properties are applied.
- Caches per-CS effective configs so resume can restore hardware programming.

Risks:
- Timing translation uses `clk_get_rate(ebid->ebi->clk)` but applies config through `ebi->smc` helpers; if EBI clock vs SMC clock differ, timing derivation could be suspect from this file alone.
- Child misconfiguration does not fail probe globally; instead the child DT node is force-disabled via `of_update_property(status="disabled")`, which is pragmatic but mutates firmware description at runtime.
- Mixed required/optional `atmel,smc-*` property handling is strict; partial property sets become errors.

Study notes:
- The driver is more of a bus/configuration manager than a memory controller itself.
- Resume behavior relies on cached post-translation register state, not reparsing DT.
