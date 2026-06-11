# Research: sources/bpf-next/drivers/sbus/char/bbc_i2c.h

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/char/bbc_i2c.h`
- Purpose: shared internal definitions for the BBC I2C core and envctrl policy layer.
- Important symbols: `struct bbc_i2c_client`, `enum fan_action`, `struct bbc_cpu_temperature`, `struct bbc_fan_control`, `struct bbc_i2c_bus`, `NUM_CHILDREN`, and public helper prototypes.
- Dependencies: Linux OF, list, waitqueue, and spinlock types.
- Integration role: ABI between `bbc_i2c.c` and `bbc_envctrl.c`; also documents that register I/O helpers are blocking.
- Risks: `bbc_i2c_bus.devs` is a fixed-size array of 8 child slots; `volatile int waiting` is used for IRQ wakeup state and may warrant scrutiny under modern concurrency expectations.
- Study notes: fan and temperature objects are organized both per-bus (`bp_list`) and globally (`glob_list`), matching the global policy logic in `bbc_envctrl.c`.
