# Research: sources/bpf-next/drivers/i2c/muxes/i2c-mux-mlxcpld.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-mlxcpld.c`
- Purpose: Mellanox CPLD-backed mux selector using a parent I2C client’s register space to switch channels.
- Important symbols: `struct mlxcpld_mux`, low-level unlocked write helper `mlxcpld_mux_reg_write()`, select/deselect callbacks, platform-data-driven probe.
- Configuration/data flow: platform data supplies `reg_size`, `sel_reg_addr`, `num_adaps`, `chan_ids[]`, and optional `completion_notify`; one-byte selectors use SMBus byte-data, two-byte selectors use raw I2C message writes.
- Dependencies: parent `i2c_client`, generic mux core, and Mellanox platform data definitions.
- Integration role: board/platform-specific mux layer for CPLD-controlled channel routing.
- Risks: no DT/ACPI path here; correctness depends on platform data; unlocked register writes intentionally bypass higher-level transfer wrappers to avoid double-locking.
- Study notes: a good example of when mux drivers must call `__i2c_*` primitives directly because the select operation itself happens on the same adapter being locked for the eventual downstream transfer.
