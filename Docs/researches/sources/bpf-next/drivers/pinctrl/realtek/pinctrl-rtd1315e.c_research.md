# Research: sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd1315e.c

Source group: `group-003036-a8d1152c9cd9`
Grouped report: `Docs/researches/groups/group-003036-a8d1152c9cd9_research.md`

## `sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd1315e.c`

- Purpose: board/SoC description driver for the RTD1315E ISO pin controller. It is almost entirely declarative: it enumerates pins, names them for the pinctrl core, defines 1-pin groups, exposes muxable functions, and maps those functions plus pad config fields onto MMIO bitfields consumed by the shared Realtek pinctrl core.
- Important symbols/configuration:
  - `enum rtd13xxe_iso_pins` is the ABI-like pin index space used everywhere else in the file.
  - `rtd1315e_iso_pins[]` gives Linux-visible pin names.
  - `DECLARE_RTD1315E_PIN`, `RTD1315E_GROUP`, and `RTD1315E_FUNC` generate the repetitive single-pin group/function metadata.
  - `rtd1315e_pin_functions[]` models the exposed mux functions: storage (`nf`, `emmc`, `sd`, `spi`), buses (`uart*`, `i2c*`, `gspi*`, `hif*`), audio (`dmic*`, `ai*`, `tdm_ai*`, `vtc_*`, `spdif*`), EJTAG/debug, PWM, USB CC, etc.
  - `rtd1315e_iso_muxes[]` is the critical hardware map: register offset, bit mask, and selector values via `RTK_PIN_MUX`/`RTK_PIN_FUNC`.
  - `rtd1315e_iso_configs[]` and `rtd1315e_iso_sconfigs[]` describe per-pad electrical controls and extended/slew-drive style settings.
  - `rtd1315e_iso_pinctrl_desc` packages everything for `rtd_pinctrl_probe()`.
- Dependencies/integration role:
  - Depends on Linux `platform_driver`, OF matching, pinctrl core, and Realtek helpers/macros from `pinctrl-rtd.h`.
  - Integrates through `compatible = "realtek,rtd1315e-pinctrl"` and `rtd_pinctrl_probe(pdev, &rtd1315e_iso_pinctrl_desc)`.
  - `arch_initcall()` registers the driver early, suggesting this controller is needed before late init for boot-critical pads.
- Risks:
  - Large hand-maintained tables are easy to desynchronize across enum, pin names, groups, function group lists, mux tables, and config tables.
  - Several pins are effectively selector/config-only (`*_LOC`, `sf_en`, `hi_width`, debug enables), so consumer mistakes in DTS can silently switch entire alternate routing domains.
  - Some declared special pins (`scan_switch`, `wd_rset`, `boot_sel`, `reset_n`, `testmode`) appear in pin/config declarations but not in `rtd1315e_pin_groups[]`; that likely means config-only handling, but it is a detail worth checking in the shared core.
- Study notes:
  - This file uses the common Realtek pattern: per-pin groups plus separate location selector pseudo-pins for routing.
  - Audio/debug multiplexing is dense around `gpio_32`-`gpio_35`, `hif_*`, and `gpio_57`-`gpio_72`; those are the conflict hotspots to inspect first when tracing DTS pinmux failures.
