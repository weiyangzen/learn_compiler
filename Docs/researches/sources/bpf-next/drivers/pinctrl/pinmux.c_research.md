# Research: sources/bpf-next/drivers/pinctrl/pinmux.c

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinmux.c`
- Purpose: core pinmux subsystem implementation: validates driver ops, converts pinctrl maps to executable settings, arbitrates pin ownership between mux users and GPIO, enables/disables mux settings, and provides debugfs plus generic function helpers.
- Important symbols: `pin_request()` / `pin_free()` enforce ownership and module refcounting; `pinmux_map_to_setting()` resolves function/group names to selectors; `pinmux_enable_setting()` requests all group pins, records `desc->mux_setting`, then calls driver `set_mux`; generic helper layer includes `pinmux_generic_add_pinfunction()` and radix-tree-backed lookup.
- Dependencies: internal `struct pin_desc` state from `core.h`, pinctrl and pinmux ops provided by individual drivers, debugfs under `CONFIG_DEBUG_FS`, radix tree for generic functions.
- Integration role: common execution engine beneath many drivers in this manifest. Drivers like `pinctrl-upboard.c` rely on generic function/group helpers defined here.
- Risks: ownership semantics depend on `ops->strict` and optional `function_is_gpio`; drivers that mis-declare these can allow double-use or false conflicts. `pinmux_select_write()` debugfs path directly invokes `set_mux()` without the full request/accounting flow, so it is operationally powerful and mainly for debugging. Core still uses devres for generic function descriptors, called out in comments as technical debt.
- Study notes: distinguish “mux owner” vs “gpio owner” in `struct pin_desc`; that split is central to how pinctrl and gpiolib coexist.
