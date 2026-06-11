# Research: sources/bpf-next/drivers/pinctrl/pinctrl-xway.c

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-xway.c`
- Purpose: monolithic pinctrl/pinconf/gpio driver for multiple Lantiq XWAY SoC families (ASE, Danube, xRX100/200/300), with large static mux databases and register-level GPIO/pull/open-drain handling.
- Important symbols: `enum xway_mux`, per-family `*_mfp`, `*_grps`, `*_funcs`, `struct pinctrl_xway_soc`; `xway_mux_apply()` writes ALT0/ALT1 mux bits; `xway_pinconf_get/set()` manipulate open-drain, pull, direction registers; `pinmux_xway_probe()` selects family data from OF match and registers via `ltq_pinctrl_register()`.
- Configuration/data model: each SoC variant declares per-pin 4-way mux options through `MFP_XWAY()`, then named groups and functions. `xway_info` is a shared mutable `ltq_pinmux_info` populated at probe time.
- Dependencies: Lantiq-specific support (`pinctrl-lantiq.h`, `lantiq_soc.h`, `ltq_r32/ltq_w32_mask`, `ltq_pinctrl_register()`, `ltq_eiu_get_irq()`), gpiolib, OF matching.
- Integration role: provides both pinctrl and standalone GPIO service; also maps GPIOs to external interrupt numbers based on variant-specific `exin` tables.
- Risks: `xway_info`, `xway_chip`, and `xway_pctrl_desc` are file-static mutable singletons, so multi-instance assumptions are weak. Register layout handling for port 3 is special-cased throughout; mistakes there would silently misconfigure pads. Data tables are extensive and easy to drift from hardware docs.
- Study notes: good reference for pre-generic-table-style pinctrl drivers where SoC support is mostly declarative but low-level access is direct MMIO.
