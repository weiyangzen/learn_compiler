# Research: sources/bpf-next/drivers/mfd/atc260x-i2c.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/atc260x-i2c.c`
- Purpose: I2C bus frontend for ATC260x PMICs.
- Important symbols: `atc260x_i2c_probe()`, local `regmap_config` filled by `atc260x_match_device()`, OF matches for `actions,atc2603c` and `actions,atc2609a`.
- Dependencies/config: depends entirely on shared core helpers for variant detection and device probe.
- Integration role: allocates device struct, records IRQ, gets variant-specific regmap configuration, initializes I2C regmap, then delegates to `atc260x_device_probe()`.
- Risks: no non-DT match support; if core match fails nothing else happens.
- Study notes: thin glue file by design.
