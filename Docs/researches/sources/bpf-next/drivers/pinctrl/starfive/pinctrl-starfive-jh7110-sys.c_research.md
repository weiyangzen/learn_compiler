# Research: sources/bpf-next/drivers/pinctrl/starfive/pinctrl-starfive-jh7110-sys.c

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/starfive/pinctrl-starfive-jh7110-sys.c`
- System-controller descriptor for JH7110, again layered on the shared core but with much richer mux metadata than AON.
- `jh7110_sys_pins[]` enumerates 64 GPIO pads plus dedicated SD/GMAC/QSPI pads.
- Two SoC-specific selector tables drive extra mux programming:
  - `jh7110_sys_func_sel[]` maps individual pins to function-select register offsets/shifts/max values.
  - `jh7110_sys_vin_group_sel[]` maps certain GPIO pads to VIN group selectors when `func == 2`.
- `jh7110_sys_set_one_pin_mux()` composes three operations: optional GPIO muxing for `func == 0`, per-pin function selection for all relevant pins, and VIN group selection for GPIO pins in function 2.
- `jh7110_sys_get_padcfg_base()` exposes two padcfg address windows with a hole for GMAC1 pins, indicating not all pins share the same pad-control region.
- Integration role: packages the SYS controller’s pin table, register bases, IRQ handler, hardware init, and callback hooks into `jh7110_sys_pinctrl_info`, bound by `"starfive,jh7110-sys-pinctrl"`.
- Risks:
  - `jh7110_set_function()` silently returns if `func > max` or if no selector entry exists, so some invalid or unsupported combinations degrade into no-ops rather than errors.
  - The padcfg hole means pinconf support is absent for some pins.
- Study notes: this file is where JH7110-specific mux semantics live; the shared core only knows how to unpack DT `pinmux` values and invoke callbacks.
