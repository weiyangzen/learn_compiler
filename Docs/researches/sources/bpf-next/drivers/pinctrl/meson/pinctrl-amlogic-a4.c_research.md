# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-amlogic-a4.c

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-amlogic-a4.c`
- Purpose: DT-driven Amlogic pinctrl/GPIO driver for newer SoCs (`a4`, `s7`, `s6`) that discovers banks, groups, functions, and per-pin mux values from the device tree rather than hardcoding large C tables.
- Important symbols/configuration: `struct aml_pinctrl`, `struct aml_gpio_bank`, `struct aml_pctl_group`, `struct aml_pmx_func`; register classes `AML_REG_PULLEN/PULL/DIR/OUT/IN/DS`; private multi-bank mux quirks via `struct multi_mux`, `s7_priv_data`, `s6_priv_data`.
- Dependencies: regmap/MMIO, generic pinctrl/gpio core, DT parsing helpers (`pinconf_generic_parse_dt_pinmux`, `pinconf_generic_parse_dt_config`), `dt-bindings/pinctrl/amlogic,pinctrl.h` for bank IDs.
- Integration role: parses child DT nodes into two categories: GPIO banks (`gpio-controller`) and function nodes (children with `pinmux` data). It then registers one pinctrl device plus one gpiochip per bank, with per-pin muxing and limited generic pinconf support.
- Risks: several paths drop or ignore errors. `aml_pmx_set_mux()` does not propagate per-pin `aml_pctl_set_function()` failures. `aml_pinconf_group_set()` ignores the return from `aml_pinconf_set()`. `aml_gpio_get()` ignores `regmap_read()` failure. The whole design is very DT-structure-sensitive: missing `reg-names`, malformed `gpio-ranges`, or unexpected parent/child naming breaks runtime parsing. Sparse global pin numbering (`bank_id << 8 | offset`) is also unusual and worth remembering while debugging.
- Study notes: drive strength is normalized to only four buckets (`500`, `2500`, `3000`, `4000` uA). Multi-bank mux quirks let a “subordinate” bank’s pins program bits in another bank’s mux register, which is the main reason for the `multi_mux` machinery. This driver is much more generic than the MTK or older Meson table-based drivers because DT supplies both group membership and mux values.
