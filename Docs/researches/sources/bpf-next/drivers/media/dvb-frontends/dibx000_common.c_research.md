# Research: sources/bpf-next/drivers/media/dvb-frontends/dibx000_common.c

Source group: `group-002112-f64602fcc782`
Grouped report: `Docs/researches/groups/group-002112-f64602fcc782_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/dibx000_common.c`
- Purpose: shared implementation of DiB family I2C-master logic. It exposes synthetic Linux `i2c_adapter`s backed by demod registers and optional I2C gating.
- Important symbols:
  - Low-level register access: `dibx000_write_word`, `dibx000_read_word`.
  - I2C engine helpers: `dibx000_master_i2c_write`, `dibx000_master_i2c_read`, `dibx000_is_i2c_done`.
  - Adapter backends: GPIO1/2 master, GPIO3/4 master, gated GPIO6/7, and gated tuner algorithms.
  - Lifecycle: `dibx000_init_i2c_master`, `dibx000_get_i2c_adapter`, `dibx000_reset_i2c_master`, `dibx000_exit_i2c_master`, `dibx000_i2c_set_speed`.
- Dependencies: Linux I2C core, mutexes, modules, and `dibx000_common.h`.
- Integration role: demod drivers such as DiB9000 embed `struct dibx000_i2c_master`, initialize it with device revision/address, and reuse the created child adapters to talk to tuners or other downstream components through the demod.
- Risks:
  - `dibx000_init_i2c_master()` logs adapter-init failures but keeps going; callers may receive a partially initialized master.
  - Read/write helpers serialize on one mutex and reuse small fixed buffers, so concurrency is safe only within this lock discipline.
  - Gated transfer functions reject `num > 32`, mirroring `msg[34]` capacity; callers must not exceed that.
  - Return conventions are mixed: some transfer functions return `0` on failure instead of negative errno.
- Study notes:
  - `base_reg` switches between `1024` and `768` depending on chip revision class.
  - Gated adapters work by prepending an “open gate” register write and appending a “close gate” write around the caller’s I2C messages.
