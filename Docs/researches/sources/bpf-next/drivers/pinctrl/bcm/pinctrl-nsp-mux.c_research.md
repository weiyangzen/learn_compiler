# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-nsp-mux.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-nsp-mux.c`
Purpose: Broadcom Northstar Plus IOMUX driver handling group muxing plus per-pin GPIO handoff for pins individually switchable to GPIO. Important symbols: `nsp_pins[]` carries pin names and `gpio_select` polarity for GPIO mode; `nsp_pin_groups[]` model shared mux fields across three bases; `nsp_pinmux_set()` detects double-configuration through `mux_log`; `nsp_gpio_request_enable()` and `nsp_gpio_disable_free()` toggle individual GPIO-select bits in `base0`. Dependencies/integration: platform resources 0/1/2, pinctrl core, DT compatible `brcm,nsp-pinmux`, and the separate `nsp-gpio-a` driver for actual GPIO operations. Risks: mux conflict checking keys only on `(base, shift)` and assumes `mux_log` initial state mirrors hardware; PWM selection depends on also enabling corresponding `gpio_b_*` path, documented only in comments; `gpio_disable_free()` flips back based on `gpio_select`, so polarity mistakes would silently remux pins wrong. Study notes: unlike NS2, DT node mapping uses `pinconf_generic_dt_node_to_map_group`, reflecting group-centric mux description.
