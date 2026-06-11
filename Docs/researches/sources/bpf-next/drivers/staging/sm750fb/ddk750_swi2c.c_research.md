# Research: sources/bpf-next/drivers/staging/sm750fb/ddk750_swi2c.c

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_swi2c.c`
- Purpose: bit-banged I2C master over SM750 GPIO pins, used when hardware I2C is absent or not used.
- Important symbols/configuration: static GPIO pin/register state (`sw_i2c_*`), low-level line drivers `sw_i2c_scl`, `sw_i2c_sda`, byte-level protocol helpers `sw_i2c_write_byte`, `sw_i2c_read_byte`, init paths `sm750_sw_i2c_init` and `sm750le_i2c_init`, public register helpers `sm750_sw_i2c_read_reg` and `sm750_sw_i2c_write_reg`.
- Dependencies: `ddk750_chip.h` for chip-type detection, `ddk750_reg.h` for GPIO register offsets, `ddk750_power.h` for `sm750_enable_gpio`, and `peek32/poke32` MMIO helpers.
- Integration role: `hw_sm750_inithw()` uses it on SM750LE to program an external DVI chip over GPIO-based I2C.
- Risks: all state is file-global, so concurrent users would race; no bus locking; `sw_i2c_ack()` is a stub, so reads do not actively ACK beyond comments claiming single-byte reads are fine; `sw_i2c_read_sda()` has suspicious logic `if ((gpio_dir & dir_mask) != ~dir_mask)` that is effectively always true for most widths; delay loop is CPU/bus-speed dependent and non-calibrated; write/read helpers ignore NACKs in higher-level read path.
- Study notes: the implementation uses open-drain behavior by switching GPIO direction rather than driving logic-high, which is the key hardware detail to remember.
