# Research: sources/bpf-next/drivers/i2c/muxes/i2c-mux-pinctrl.c

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-pinctrl.c`
- Purpose: software I2C mux that switches bus routing by selecting pinctrl states instead of programming a mux chip.
- Important symbols/config: `struct i2c_mux_pinctrl` stores the `pinctrl` handle plus one `pinctrl_state *` per channel; `"idle"` is a special last `pinctrl-names` entry and enables `deselect`.
- Dependencies: platform driver model, OF properties `i2c-parent` and `pinctrl-names`, pinctrl consumer API, and an internal pinctrl-core structure (`struct pinctrl_setting`) via `../../pinctrl/core.h`.
- Integration role: probe resolves the parent I2C adapter, allocates an `i2c_mux_core`, looks up each named pinctrl state, checks whether all states map back to the same root I2C adapter, and creates one child adapter per non-idle state.
- Risks: relies on pinctrl internal data structures, so this driver is tightly coupled to pinctrl core internals; `"idle"` must be last or probe fails; mux locking is disabled if states do not share one root adapter.
- Study notes: `i2c_mux_pinctrl_root_adapter()` is the key safety check for `mux_locked`; remove only tears down child adapters and drops the parent adapter reference.
