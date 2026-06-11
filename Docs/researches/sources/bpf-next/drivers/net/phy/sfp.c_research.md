# Research: sources/bpf-next/drivers/net/phy/sfp.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/sfp.c`
Purpose: full SFP cage/socket driver implementing GPIO/I2C access, EEPROM parsing, module quirks, optional MDIO-over-I2C PHY discovery, hwmon, and the main module/device/link state machines.
Important symbols/config: `struct sfp` is the central runtime object; state enums split module/device/main state; transport abstraction chooses raw I2C vs SMBus byte ops; `sfp_sm_*()` functions drive insertion, power mode, PHY probing, LOS/TX_FAULT handling, and upstream notifications; quirk tables adjust capability parsing and hardware behavior for many vendor modules; `sfp_hwmon_*()` exposes DOM/DDM data when available.
Dependencies/integration: uses GPIO descriptors/IRQs, I2C, mdio-i2c, phylib, platform driver binding via `sff,sff`/`sff,sfp`, rtnl, debugfs, and the bus-side API from `sfp-bus.c`.
Risks/study notes: concurrency is nontrivial across `st_mutex`, `sm_mutex`, workqueues, and rtnl; module behavior is highly quirk-driven; some modules force byte-at-a-time EEPROM access, which disables/coarsens features; Cotsworks fixup rewrites EEPROM contents in-place; PHY probing depends on inferred MDIO protocol and retry timing, especially for RollBall/Realtek-emulated modules.
