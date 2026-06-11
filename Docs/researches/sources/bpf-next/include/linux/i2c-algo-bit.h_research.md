# Research: sources/bpf-next/include/linux/i2c-algo-bit.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/i2c-algo-bit.h`
Purpose: algorithm interface for bit-banged I2C adapters. Important symbols: `struct i2c_algo_bit_data` with SDA/SCL set/get callbacks, pre/post transfer hooks, timing fields, `can_do_atomic`, plus `i2c_bit_add_bus()`, `i2c_bit_add_numbered_bus()`, and exported `i2c_bit_algo`. Dependencies/integration: plugs a software bit-banging backend into the generic I2C core via `struct i2c_adapter` and `struct i2c_algorithm`. Risks/study notes: timing constraints are documented inline and are central for standards compliance; `can_do_atomic` tells the core these callbacks do not sleep, which changes late/atomic accessibility expectations.
