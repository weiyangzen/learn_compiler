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

## `sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd1319d.c`

- Purpose: equivalent ISO pinctrl description for RTD1319D, with a broader feature set than RTD1315E. It defines the SoC-specific pin namespace and the register/value mappings the shared Realtek pinctrl driver needs.
- Important symbols/configuration:
  - `enum rtd13xxd_iso_pins` and `rtd1319d_iso_pins[]` define the pin index/name surface, including extra smart-card/test/debug related pins compared with RTD1315E.
  - `rtd1319d_pin_functions[]` adds functions like `tp0/tp1`, `sc0/sc1` plus `sc*_data*` routing selectors, `sdio`, `qam_agc_if*`, `vfd`, and `secpu_ejtag_*`.
  - `rtd1319d_iso_muxes[]` contains the hardware truth table. Notable special selector registers are:
    - `0x120` for UART/GSPI/width/SF/trace/AUCPU/ACPU/VCPU/SCPU/DMIC locators.
    - `0x124` for `EJTAG_SECPU_LOC`.
    - `0x128` for VTC/TDM/AI/SPDIF location control.
    - `0x12c` for HIF enable routing.
    - `0x188` for `SC0_LOC` and `SC1_LOC` data-lane selection.
  - `rtd1319d_iso_configs[]` and `rtd1319d_iso_sconfigs[]` assign pull/drive/schmitt-like settings to selected pads.
  - `rtd1319d_iso_pinctrl_desc` is the descriptor passed to `rtd_pinctrl_probe()`.
- Dependencies/integration role:
  - Same stack as the other files: Linux pinctrl/platform/OF infrastructure plus `pinctrl-rtd.h`.
  - Bound by `compatible = "realtek,rtd1319d-pinctrl"` and exported to the shared core through a single probe call.
  - `MODULE_DEVICE_TABLE(of, ...)` is present, so modalias-based module autoloading should work.
- Risks:
  - The smart-card routing is split between normal pad muxing (`sc0`, `sc1`) and separate selector pseudo-pins (`sc0_loc`, `sc1_loc`); DTS authors must configure both correctly.
  - Dense reuse of `gpio_32`-`gpio_35`, `hif_*`, and `gpio_57`-`gpio_64` for SD/audio/EJTAG/test-point functions makes conflict bugs likely.
  - `rtd1319d_iso_muxes[]` explicitly sets `[RTD1319D_ISO_TESTMODE] = {0}` instead of a real mux entry, so testmode is config-visible but not function-muxed here.
  - As in RTD1315E, some special pins are declared/configured without appearing in `rtd1319d_pin_groups[]`, implying config-only treatment that depends on shared-core behavior.
- Study notes:
  - Compared with RTD1315E, this variant extends the ISO controller into more manufacturing/debug and peripheral-routing territory.
  - The `*_LOC` pseudo-pins are the conceptual key: they are not payload pads, but control bits that choose which real pad cluster a peripheral uses.

## `sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd1619b.c`

- Purpose: RTD1619B ISO pinctrl description, again feeding a mostly data-driven SoC map into the common Realtek pinctrl implementation. This variant emphasizes storage mode sharing and richer debug routing.
- Important symbols/configuration:
  - `enum rtd16xxb_iso_pins` / `rtd1619b_iso_pins[]` define the pin index/name set, including explicit SPI flash/NAND pins (`spi_ce_n`, `spi_sck`, `spi_so`, `spi_si`) and several EJTAG targets (`ve3`, `aucpu0`, `aucpu1`).
  - `rtd1619b_pin_functions[]` exposes distinct storage personalities: `nf`, `nf_spi`, `spi`, `pmic`, `emmc_spi`, `emmc`, alongside peripheral/audio/debug functions.
  - `rtd1619b_iso_muxes[]` shows several notable architectural differences:
    - Storage pins are concentrated at low offsets (`0x0`) with small selector widths.
    - No `iso_tristate` function tables here; mux choices are simpler than the 13xx parts.
    - Separate selector pseudo-pins exist for `sdio_loc`, `hi_loc`, `iso_gspi_loc`, multiple PWM open-drain enables, and multiple EJTAG target locators.
  - `rtd1619b_iso_configs[]` and `rtd1619b_iso_sconfigs[]` cover pad electrical settings for both storage and GPIO-style pads.
  - `rtd1619b_iso_pinctrl_desc` is handed to the shared probe.
- Dependencies/integration role:
  - Same dependency pattern: Linux OF/platform/pinctrl plus Realtek core macros/helpers from `pinctrl-rtd.h`.
  - Bound by `compatible = "realtek,rtd1619b-pinctrl"` and registered with `arch_initcall()`.
  - Unlike the other two files, this snippet does not include `MODULE_DEVICE_TABLE(of, rtd1619b_pinctrl_of_match)`.
- Risks:
  - Storage mode overlap is the main complexity: `nf`, `nf_spi`, `spi`, `emmc`, and `emmc_spi` share pads and selector fields, so bad DTS combinations can break boot media or PMIC access.
  - Multiple EJTAG families (`scpu/acpu/vcpu/ve3/aucpu0/aucpu1`) compete for the same pad banks, especially `gpio_2`-`gpio_6`, `gpio_32`-`hif_clk`, and `gpio_71`-`gpio_76`.
  - Missing `MODULE_DEVICE_TABLE(of, ...)` may matter for module autoloading if this driver is built as a module.
  - `DECLARE_RTD1619B_PIN` omits `__maybe_unused`, unlike the 13xx files; harmless if all groups are referenced, but less tolerant of future partially-used pin additions.
- Study notes:
  - This file is useful to study Realtek’s “selector pin” model in a more advanced form: control signals like `pwm_*_open_drain_en_*` and `ejtag_*_loc` are represented as pins/groups/functions even though they are really register-controlled routing or mode bits.
  - The most important read path is `rtd1619b_iso_muxes[]`; the function/group arrays mostly provide names, while the mux table captures the actual hardware encoding.
