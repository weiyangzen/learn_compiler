# Research: sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd.c

Source group: `group-003035-af505b1c03a5`
Grouped report: `Docs/researches/groups/group-003035-af505b1c03a5_research.md`

## `sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd.c`
Purpose: Common Realtek DHC pinctrl engine. It implements generic group/function enumeration, mux programming, pinconf writes through regmap/MMIO, and suspend/resume register save-restore for SoC-specific descriptor tables.

Important symbols/configuration:
- `struct rtd_pinctrl` holds device state, descriptor pointers, MMIO base, regmap wrapper, and suspend snapshots.
- `rtd_pinctrl_ops`, `rtd_pinmux_ops`, and `rtd_pinconf_ops` are the core pinctrl interfaces.
- `rtd_pconf_parse_conf()` is the key config translator for generic pinconf plus custom params `RTD_DRIVE_STRENGH_P`, `RTD_DRIVE_STRENGH_N`, `RTD_DUTY_CYCLE`, and `RTD_HIGH_VIL`.
- `rtd_pinctrl_set_one_mux()` uses `regmap_update_bits()` against per-pin mux descriptors; `gpio_request_enable` hardwires function `"gpio"`.
- `realtek_pinctrl_suspend()` / `resume()` save and restore specified register ranges from `info->pin_range`.

Dependencies/integration:
- Relies entirely on SoC-provided `struct rtd_pinctrl_desc` tables from companion files and on Linux pinctrl/pinconf/regmap/MMIO helpers.
- `devm_regmap_init_mmio()` wraps the same MMIO resource also stored as `base`, enabling both regmap updates and direct debug reads.
- The PM ops are exported for reuse by SoC frontend drivers.

Risks:
- `rtd_pconf_parse_conf()` has several visible encoding issues:
  - `PIN_CONFIG_SLEW_RATE` computes `set_val` but writes `val = arg << sr_off`, so raw microsecond-like input values are shifted directly.
  - `RTD_HIGH_VIL` sets `val = 1` instead of `BIT(hvil_off)`, which only works if the field is bit 0.
  - `RTD_DUTY_CYCLE` uses `config_desc->reg_offset` instead of `sconfig_desc->reg_offset`.
- Descriptor lookups index `muxes[pin]` and `configs[pin]` directly by pin number, so tables must be densely aligned with pin numbering.
- `rtd_pin_config_get()` is effectively unimplemented and always returns `-ENOTSUPP`, so pinconf is write-only from the API perspective.
- `rtd_pinctrl_set_one_mux()` silently returns success when a pin has no mux descriptor (`NULL`/unsupported pin), which can hide incomplete SoC data.

Study notes:
- The code is descriptor-driven; understanding the companion header structures is more important than the control flow.
- Suspend/resume only saves ranges explicitly listed in `pin_range`, not the full pinctrl space.
