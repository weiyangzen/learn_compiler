# Research: sources/bpf-next/drivers/staging/sm750fb/ddk750_swi2c.h

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_swi2c.h`
- Purpose: public interface for the software I2C helper.
- Important symbols/configuration: default pins `DEFAULT_I2C_SCL`/`DEFAULT_I2C_SDA`; exported APIs `sm750_sw_i2c_init`, `sm750_sw_i2c_read_reg`, `sm750_sw_i2c_write_reg`.
- Dependencies: included by callers that want GPIO-I2C access; implementation lives in `ddk750_swi2c.c`.
- Integration role: small façade separating the rest of the driver from bit-bang details.
- Risks: header duplicates default-pin macros that also exist in `ddk750_reg.h`, so divergence is possible.
- Study notes: this file is intentionally thin; the real protocol behavior is entirely in the `.c`.
