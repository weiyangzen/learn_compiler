# Research: sources/bpf-next/drivers/input/misc/cma3000_d0x_i2c.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/cma3000_d0x_i2c.c`
- Purpose: I2C frontend for the CMA3000 common core.
- Important symbols: `cma3000_i2c_set()`, `cma3000_i2c_read()`, `cma3000_i2c_bops`, and thin probe/remove/PM wrappers.
- Dependencies: I2C SMBus byte access and the common core in `cma3000_d0x.c`.
- Integration role: translates device accesses into SMBus byte operations and delegates almost all logic to `cma3000_init()/exit()/suspend()/resume()`.
- Risks: none beyond the common core’s assumptions; transport only logs the string tag passed by callers.
- Study notes: `ctrl_mod` is fixed to I2C bus mode and injected into the CMA3000 control register by the common core.
