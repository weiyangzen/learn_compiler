# Research: sources/bpf-next/drivers/misc/gehc-achc.c

Source group: `group-002303-2c595d534865`
Grouped report: `Docs/researches/groups/group-002303-2c595d534865_research.md`

## `sources/bpf-next/drivers/misc/gehc-achc.c`
- Purpose: SPI driver for GEHC ACHC hardware, mainly providing a sysfs-triggered firmware update path that reprograms an NXP MCU over its EzPort programming interface on an ancillary SPI chip select.
- Important symbols: `struct achc_data`, programming helpers `ezport_start_programming()` / `ezport_stop_programming()`, flash operations `ezport_bulk_erase()`, `ezport_section_erase()`, `ezport_flash_transfer()`, `ezport_flash_compare()`, and sysfs attrs `update_firmware` and `reset`.
- Dependencies/config: primary SPI device plus an ancillary SPI device from the second `reg` entry, reset GPIO `"reset"`, firmware loader for fixed image name `achc.bin`, SPI bus locking during EzPort mode entry.
- Integration role: probe configures the primary SPI device, instantiates the ancillary EzPort device, acquires reset GPIO, and publishes sysfs controls; firmware flashing is serialized with `device_lock`.
- Risks: `ezport_firmware_flash_data()` checks `ret & EZPORT_STATUS_FS` after `ezport_bulk_erase()`, but that helper returns `0` on success rather than a status register, so the post-erase security-state check is ineffective; firmware name is hard-coded and there is no visible image version/signature validation; secure-mode devices skip verification because fast read is blocked.
- Study notes: entering programming mode depends on asserting chip select, then pulsing reset; compare reads use `FAST_READ` and account for the dummy byte before actual payload data.
