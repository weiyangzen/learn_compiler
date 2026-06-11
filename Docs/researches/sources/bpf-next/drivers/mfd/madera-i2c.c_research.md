# Research: sources/bpf-next/drivers/mfd/madera-i2c.c

Source group: `group-002291-51cc664c6011`
Grouped report: `Docs/researches/groups/group-002291-51cc664c6011_research.md`

## `sources/bpf-next/drivers/mfd/madera-i2c.c`
Purpose: I2C transport frontend for Madera codecs; selects variant-specific regmap configs and delegates everything else to `madera_dev_init()`.

Important symbols/configuration:
- Probe maps match data `enum madera_type` to `cs47lxx_*_i2c_regmap` pairs.
- `madera->regmap` and `madera->regmap_32bit` are both initialized over I2C.
- Stores `type`, `type_name`, `dev`, and `irq`, then calls `madera_dev_init()`.

Dependencies/integration:
- Depends on `madera.h` declarations and variant regmap configs/patches defined elsewhere.
- Uses `madera_pm_ops` and `madera_of_match` from the core file.
- Remove calls `madera_dev_exit()`.

Risks:
- Probe fails if kernel is built without support for the matched codec, even if the top-level MFD frontend is present.
- No extra cleanup here beyond `madera_dev_exit()`; correctness is centralized in the core.

Study notes:
- This file is thin by design.
- Compare it with `madera-spi.c`; the only meaningful difference is the regmap transport initializer.
