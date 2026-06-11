# Research: sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzg2l.c

Source group: `group-003056-3f4be8516d00`
Grouped report: `Docs/researches/groups/group-003056-3f4be8516d00_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzg2l.c`
- **Purpose:** Main Renesas RZ/G2L-family pinctrl/GPIO driver core. The visible code covers muxing, pin configuration, GPIO operations, GPIO-to-IRQ mapping, suspend/resume state save/restore, and SoC-specific data tables for `r9a07g043/044`, `r9a08g045`, `r9a09g047/056/057`.
- **Important symbols/configuration:** Capability bits (`PIN_CFG_*`) are densely encoded into per-pin/per-port `u64` descriptors via `RZG2L_GPIO_PORT_*`, `RZG2L_SINGLE_PIN_PACK`, and `RZG2L_VARIABLE_PIN_CFG_PACK`. `struct rzg2l_hwcfg` carries register layout and electrical tables; `struct rzg2l_pinctrl_data` wires SoC-specific names, pin tables, callbacks, and custom pinconf params. `renesas,output-impedance` is a custom RZ/V2H binding.
- **Dependencies/integration:** Relies on Linux generic pinctrl/pinmux/pinconf helpers, GPIO chip + hierarchical IRQ infrastructure, DT bindings under `dt-bindings/pinctrl/renesas,*`, and platform clock/resource APIs. DT parsing dynamically creates generic pin groups/functions from `pinmux` arrays or per-pin config maps from `pins`.
- **Integration role:** This is the family template: SoC differences are expressed mostly as static tables/callbacks (`pwpr_pfc_lock_unlock`, `pmc_writeb`, `pin_to_oen_bit`, bias conversions). It also bridges electrical config state with runtime GPIO and wakeup/IRQ behavior.
- **Risks:** The file is highly table-driven, so wrong pin descriptors or `n_*` counts silently misroute register accesses. Variable-config ports and dedicated-pin caches add complexity. IRQ restore and suspend/resume ordering are hardware-sensitive. Some logic depends on name-based OEN mapping for newer SoCs, which is brittle if pin names change.
- **Study notes:** Follow the path `of match -> rzg2l_pinctrl_data -> rzg2l_pinctrl_register() -> DT-created groups/functions -> set_mux/pinconf/gpio`. The most important abstractions are the descriptor packing macros, `rzg2l_validate_pin()`, `rzg2l_pinctrl_pinconf_{get,set}()`, and the PM cache helpers.
