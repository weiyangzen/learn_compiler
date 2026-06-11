# Research: sources/bpf-next/include/linux/i2c-mux.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/i2c-mux.h`
Purpose: infrastructure for I2C multiplexers, arbitrators, and gates that expose child adapters behind a parent adapter. Important symbols: `struct i2c_mux_core`, allocation flags (`I2C_MUX_LOCKED`, `ARBITRATOR`, `GATE`), `i2c_mux_alloc()`, `i2c_mux_add_adapter()`, `i2c_mux_del_adapters()`, `i2c_mux_priv()`, and `i2c_root_adapter()`. Dependencies/integration: sits on top of the I2C core and device model; drivers provide select/deselect callbacks and receive child adapters managed by this core. Risks/study notes: locking/arbitration semantics are encoded in flags and affect how the core serializes parent-bus access; child adapters are created with a `chan_id` contract passed back into callbacks.
