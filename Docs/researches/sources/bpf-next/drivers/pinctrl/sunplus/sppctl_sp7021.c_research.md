# Research: sources/bpf-next/drivers/pinctrl/sunplus/sppctl_sp7021.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunplus/sppctl_sp7021.c`
Defines the SP7021 Sunplus pinctrl data tables: GPIO name/index lists, all-pin descriptors, pinmux-capable pin list, function groups, and the master `sppctl_list_funcs[]` function registry.

Important symbols/configuration: `D_PIS`, `D`, `P` generate pin names/IDs; `sppctl_gpio_list_s`, `sppctl_pins_gpio`, `sppctl_pins_all`, `sppctl_pmux_list_s` describe the exposed pin universe; many `pins_*` arrays plus `sp7021grps_*` group tables feed `FNCE(...)` entries; `sppctl_list_funcs[]` mixes flat mux functions (`FNCN`) and grouped functions (`FNCE`) and intentionally reserves the first two dummy slots for compatibility.

Dependencies/integration: depends on Linux pinctrl/GPIO headers plus local `sppctl.h` macros/types (`sppctl_grp`, `sppctl_func`, `EGRP`, `FNCN`, `FNCE`, `pinmux_type_*`). This file is data-only and is meant to be consumed by the common Sunplus pinctrl driver core.

Risks: register bit positions and group ordering are ABI-like and fragile; many groups overlap pins heavily, so mux conflicts are easy; the compatibility note means consumers may rely on stable function indices; `pins_spi42` uses `D(9, 8)`, which is outside the visible 0-7 per-bank pattern and aliases numerically to `D(10, 0)`, worth verifying against hardware docs.

Study notes: pin classes are split between GPIO-only/IOP-only and muxable pins; grouped functions encode register word, bit offset, and selection width in `FNCE`; this file is a good map of SP7021 peripheral-to-pin routing policy.
