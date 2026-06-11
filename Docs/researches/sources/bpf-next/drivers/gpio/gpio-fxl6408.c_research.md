# Research: sources/bpf-next/drivers/gpio/gpio-fxl6408.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-fxl6408.c`
Fairchild FXL6408 I2C GPIO expander driver built entirely on `gpio-regmap` plus a device-id sanity check. The regmap access tables encode the visible register ABI, probe verifies the manufacturer bits in `DEVICE_ID`, forces `OUTPUT_HIGH_Z` off so outputs actually drive, and PM resume just re-syncs the cached regmap state. Dependencies are standard I2C/regmap/gpio-regmap layers; risk/study is mostly around the register-access policy and the fact that High-Z behavior is globally normalized at probe.
