# Research: sources/bpf-next/drivers/rtc/rtc-isl12026.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-isl12026.c`
Purpose: I2C RTC driver for ISL12026 plus a separate nvmem view of the chip’s EEPROM at address `0x57`. Important symbols: write-arming sequence `isl12026_arm_write()/disarm_write()`, RTC field block starting at `ISL12026_REG_SC`, separate dummy client `nvm_client`, paged EEPROM writer `isl12026_nvm_write()`, and DT-driven power-mode forcing in `isl12026_force_power_modes()`. Dependencies/integration: raw `i2c_transfer()` messaging, RTC core, nvmem core, OF properties. Risks/study notes: no alarms or IRQ support; writes depend on multi-step SR state changes and fixed post-write sleeps; the EEPROM write path holds `rtc->ops_lock` while chunking page writes, so long writes serialize all RTC operations.
