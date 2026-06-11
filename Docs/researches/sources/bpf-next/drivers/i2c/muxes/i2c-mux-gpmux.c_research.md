# Research: sources/bpf-next/drivers/i2c/muxes/i2c-mux-gpmux.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-gpmux.c`
- Purpose: I2C mux driver that uses the generic mux-controller subsystem instead of raw GPIOs or device-specific registers.
- Important symbols: `struct mux`, `i2c_mux_select()`, `i2c_mux_deselect()`, `mux_parent_adapter()`, platform probe iterating child `reg` values.
- Configuration/data flow: DT provides `i2c-parent` plus child `reg` channel numbers; optional `mux-locked` boolean is copied into the generic mux core.
- Dependencies: mux-controller consumer API, OF, generic I2C mux core.
- Integration role: adapter factory for systems that already model the selector as a reusable `mux_control`.
- Risks: channel `reg` must be within `mux_control_states()`; deselect is skipped after a failed select to avoid undoing unknown state.
- Study notes: this is one of the thin wrappers in the directory; most logic is “translate DT channel numbers into mux-control selects plus child adapters.”
