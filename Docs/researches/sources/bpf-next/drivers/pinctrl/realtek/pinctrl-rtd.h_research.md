# Research: sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd.h

Source group: `group-003035-af505b1c03a5`
Grouped report: `Docs/researches/groups/group-003035-af505b1c03a5_research.md`

## `sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd.h`
Purpose: Shared descriptor schema and helper macros for Realtek pinctrl SoC definitions.

Important symbols/configuration:
- Descriptor types split responsibilities cleanly:
  - `rtd_pin_group_desc` and `rtd_pin_func_desc` define pinctrl-facing groups/functions.
  - `rtd_pin_desc` and `rtd_pin_mux_desc` describe per-pin mux registers and encodings.
  - `rtd_pin_config_desc` and `rtd_pin_sconfig_desc` describe standard and special config bitfields.
  - `rtd_pin_range` / `rtd_reg_range` describe suspend-save register windows.
- `NA` is the sentinel for unsupported offsets; `PADDRI_4_8` and `PADDRI_2_4` encode drive-strength field semantics.
- Macros like `RTK_PIN_MUX`, `RTK_PIN_CONFIG`, `RTK_PIN_CONFIG_V2`, `RTK_PIN_CONFIG_I2C`, `RTK_PIN_SCONFIG`, and `RTK_PIN_FUNC` make SoC tables concise.
- `rtd_pinctrl_probe()` and `realtek_pinctrl_pm_ops` are the exported common entry points.

Dependencies/integration:
- Frontend SoC drivers are expected to instantiate a `struct rtd_pinctrl_desc` and hand it to `rtd_pinctrl_probe()`.

Risks:
- The common code depends on dense array indexing by pin number for `muxes` and `configs`; this header does not enforce that invariant.
- Several fields are raw offsets/mask widths with no validation layer, so bad table data directly becomes bad register writes.

Study notes:
- This header defines the real ABI between SoC-specific Realtek pin tables and the shared engine in `pinctrl-rtd.c`.
- The macros are worth reading alongside `rtd_pconf_parse_conf()` and `rtd_pinctrl_set_one_mux()` because field naming there maps directly onto the parser logic.
