# Research: sources/bpf-next/drivers/i2c/i2c-mux.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-mux.c`
- Purpose: generic infrastructure for representing muxed/arbitrated/gated bus segments as child `i2c_adapter`s.
- Important symbols: `i2c_mux_alloc()`, `i2c_mux_add_adapter()`, `i2c_mux_del_adapters()`, `i2c_root_adapter()`, plus the private xfer shims `i2c_mux_master_xfer()`/`__i2c_mux_master_xfer()` and SMBus equivalents.
- Configuration/data flow: each child channel gets `struct i2c_mux_priv` containing a synthetic adapter and algorithm; select/deselect callbacks wrap parent transfers; lock behavior differs between `I2C_MUX_LOCKED` and parent-lock-only modes.
- Dependencies: core transfer and SMBus functions, adapter depth/locking helpers, OF/ACPI metadata propagation, and sysfs links between mux device and channel adapters.
- Integration role: every concrete mux driver in `drivers/i2c/muxes/` builds on this layer instead of reimplementing child adapters.
- Risks: nested locking is subtle; wrong use of locked vs unlocked callbacks can deadlock or recurse into the parent bus incorrectly; OF node selection logic supports multiple DT styles and is easy to misread.
- Study notes: the core design is “child adapter as proxy”; understanding `algo_data -> muxc -> parent` makes the concrete mux drivers much easier to follow.
