# Research: sources/bpf-next/drivers/i2c/busses/i2c-simtec.c

Source group: `group-001914-c8ead56650f4`
Grouped report: `Docs/researches/groups/group-001914-c8ead56650f4_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-simtec.c`
- Purpose/integration: generic Simtec platform I2C adapter implemented entirely with `i2c-algo-bit`, exposing a bit-banged bus over a tiny MMIO control register.
- Important symbols/config: `simtec_i2c_setsda/setscl/getsda/getscl` map logical line changes onto command/status bits in one byte-wide register; probe sets up `struct i2c_algo_bit_data` with fixed `udelay = 20` and `timeout = HZ`; adapter creation is delegated to `i2c_bit_add_bus()`.
- Risks/study notes: timing and bus behavior are software-driven, so performance is low and clock stretching support is limited to what the generic bit algorithm can infer from `getscl`; there is no PM, interrupting, or bus recovery customization; resource handling is older manual MMIO reservation/mapping.
