# Research: sources/bpf-next/drivers/mfd/lochnagar-i2c.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/lochnagar-i2c.c`
Purpose: I2C core for Cirrus Logic Lochnagar boards, identifying board generation, applying regmap patches, and populating OF child devices after reset/boot synchronization.  
Important symbols/configuration: per-generation `lochnagar_config` with register-map policy and patch list, boot polling in `lochnagar_wait_for_boot()`, and exported `lochnagar_update_config()` for Lochnagar2 analogue-path synchronization.  
Dependencies/integration: uses reset/present GPIOs, DT match data for `cirrus,lochnagar1/2`, regmap with strict readable/volatile filters, and `devm_of_platform_populate()` rather than explicit MFD cell arrays.  
Risks/study notes: this is firmware-sensitive; device ID comes from reading the reset register after boot, and analogue-path updates require lock-held two-step toggling plus poll.
