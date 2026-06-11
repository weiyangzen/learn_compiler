# Research: sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzn1.c

Source group: `group-003056-3f4be8516d00`
Grouped report: `Docs/researches/groups/group-003056-3f4be8516d00_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzn1.c`
- **Purpose:** Pin controller for RZ/N1 with explicit support for the hardware’s multi-level mux model, including special MDIO level-3 routing.
- **Important symbols/configuration:** `struct rzn1_pinctrl_regs` mirrors the register block; `RZN1_L1_*` macros define level-1 field positions; `rzn1_set_hw_pin_func()` translates the compounded software function numbering into level-1/2/3 register writes. `struct rzn1_pin_group` stores parsed DT groups as `(pins, pin_ids)`.
- **Dependencies/integration:** Uses DT `pinmux` data encoded as `<PIN_FUNC_ID CONFIG...>` and generic pinctrl/pinmux/pinconf interfaces. Hardware write-protection is handled by `rzn1_hw_set_lock()` using the physical `status_protect` address convention.
- **Integration role:** Unlike the RZG2L driver, this one builds its function/group database entirely from DT at probe time (`rzn1_pinctrl_probe_dt()`), then exposes generic pinctrl ops over that dynamic model.
- **Risks:** Concurrency is explicitly not protected inside `rzn1_set_hw_pin_func()`, assuming outer serialization. MDIO function conflicts only log warnings, so conflicting DT states may still proceed. The compounded function-number scheme is compact but easy to misuse if bindings or constants drift.
- **Study notes:** The critical path is `probe_dt -> parse_functions/groups -> set_mux -> rzn1_set_hw_pin_func()`. For pinconf, only pull, drive strength, and high-impedance are exposed in the visible code; all are stored in level-1 registers.
