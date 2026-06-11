# Research: sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd1619b.c

Source group: `group-003036-a8d1152c9cd9`
Grouped report: `Docs/researches/groups/group-003036-a8d1152c9cd9_research.md`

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
