# Research: sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-nomadik.c

Source group: `group-003014-f748f94f3aab`
Grouped report: `Docs/researches/groups/group-003014-f748f94f3aab_research.md`

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-nomadik.c`
- Common Nomadik pinctrl/pinmux/pinconf driver. It bridges Linux pinctrl APIs to Nomadik GPIO hardware, and relies on SoC-specific tables from the DB8500/STN8815 files plus GPIO chip state populated by `gpio-nomadik`.
- The big conceptual piece is the packed 32-bit pin configuration format defined by `PIN_*` macros. It encodes pin number, alt function, pulls, direction/value, sleep-mode behavior, GPIO-mode override, and low-EMI state. DT properties like `ste,input`, `ste,output`, `ste,sleep-*`, `ste,gpio` are translated into these bitfields.
- Key runtime structures/functions are `struct nmk_pinctrl`, global `nmk_gpio_chips[]`, `nmk_pmx_set()` for mux changes, `nmk_pin_config_set()` for electrical config, `nmk_pinctrl_dt_node_to_map()` for DT translation, and `nmk_pinctrl_probe()` for SoC selection and GPIO/PRCM discovery.
- A distinctive integration detail is Alternate-C handling. `nmk_pmx_set()` treats ALT C specially, using `nmk_gpio_glitch_slpm_init()/restore()` and `__nmk_gpio_set_mode_safe()` to avoid glitches when both AFSLA/AFSLB bits change. For DB8500 it also calls `nmk_prcm_altcx_set_mode()` to toggle extra PRCM GPIOCR bits for ALT C1..C4.
- Dependencies are broad: pinctrl core, pinmux/pinconf helpers, OF/fwnode parsing, clocks, IRQ infrastructure, and Nomadik GPIO helper functions such as `nmk_gpio_populate_chip()`, `__nmk_gpio_make_output()`, `__nmk_gpio_set_slpm()`, and debug helpers defined elsewhere.
- Visible risks: `nmk_dt_pin_config()` always returns `0`, even when a DT choice index is out of range, so bad DT values can be silently ignored/merged. `nmk_find_pin_name()` can return `NULL`, but config-map creation does not validate that before storing `group_or_pin`. `pin_config_get` is unimplemented, so readback support is intentionally absent. This file also assumes the SoC tables are internally consistent; string typos in those tables will only surface indirectly at mux time.
