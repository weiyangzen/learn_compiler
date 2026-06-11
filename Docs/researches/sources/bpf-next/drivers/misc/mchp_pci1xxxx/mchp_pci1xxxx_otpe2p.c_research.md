# Research: sources/bpf-next/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_otpe2p.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mchp_pci1xxxx/mchp_pci1xxxx_otpe2p.c`
- Purpose: auxiliary NVMEM provider exposing on-device EEPROM and OTP storage through MMIO command registers.
- Important symbols/config: register map macros for EEPROM and OTP engines; `struct pci1xxxx_otp_eeprom_device`; lock helpers `set_sys_lock/release_sys_lock`; NVMEM callbacks `pci1xxxx_eeprom_read/write` and `pci1xxxx_otp_read/write`.
- Dependencies: auxiliary bus, NVMEM core, `read_poll_timeout`, MMIO accessors, BAR offset info supplied by the parent driver.
- Integration role: registers up to two NVMEM devices on probe: EEPROM only if `is_eeprom_responsive()` succeeds, OTP always; powers OTP up on probe and down on remove.
- Risks: operations are byte-at-a-time and potentially slow; no explicit driver-local mutex around the shared system lock and MMIO command engine; write paths clip requests at device size instead of rejecting overruns.
- Study notes: the driver requests/maps a PF3-specific subregion at `region_start + 0x2000`; OTP writes enable byte-program mode per byte and poll `OTP_STATUS_BUSY_BIT` plus `OTP_FAIL_BIT`.
