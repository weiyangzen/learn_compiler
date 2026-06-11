# Research: sources/bpf-next/drivers/i2c/busses/i2c-versatile.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-versatile.c`
- Purpose: Minimal ARM Versatile platform I2C driver implemented via the generic `i2c-algo-bit` bit-banging framework.
- Important symbols/config: simple register interface (`I2C_CONTROL`, `I2C_CONTROLS`, `I2C_CONTROLC`), GPIO-like `SCL`/`SDA` bits, and static `i2c_versatile_algo` with `udelay = 30`, `timeout = HZ`.
- Dependencies: platform/MMIO resource mapping and `i2c-algo-bit`.
- Integration role: `probe()` maps the register block, drives both lines high, copies the template bit-bang algorithm into instance storage, and registers a numbered bus using `dev->id`.
- Risks: no explicit bus recovery or electrical checks beyond reading line status; timing is fixed in code rather than firmware-configurable.
- Study notes: this is a thin hardware shim around `i2c-algo-bit`; all real protocol sequencing lives in the generic bit-bang layer.
