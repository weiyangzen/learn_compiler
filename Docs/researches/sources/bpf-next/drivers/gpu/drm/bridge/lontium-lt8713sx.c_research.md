# Research: sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt8713sx.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt8713sx.c`
- Purpose: minimal DRM bridge wrapper plus firmware updater for LT8713SX. The visible bridge side only chains to the next bridge; most code is firmware-flash management over I2C/regmap.
- Important symbols/config: `FW_FILE` is `lt8713sx_fw.bin`; 16-bit logical register space is exposed through paged regmap; `struct lt8713sx` stores firmware buffer, CRCs, bank count, GPIOs, and `ocm_lock` used to stop on-chip MCU during register access.
- Core flow: probe sets up regmap, next bridge, GPIOs, regulators, reset, CRC8 table, and sysfs attribute group. Writing sysfs `lt8713sx_firmware` triggers `lt8713sx_firmware_update()`, which loads firmware, pads to 256 KiB, computes main/bank CRCs, erases flash, writes SRAM-backed pages, validates CRCs, and resets the device.
- Dependencies/integration: firmware loader, CRC8 helpers, regmap page windowing, optional enable GPIO, regulators `vdd` and `vcc`, DRM OF bridge discovery.
- Risks: many helper writes ignore return values entirely; sysfs firmware trigger ignores input payload and performs a full update unconditionally; the driver provides almost no display-mode logic, so it depends heavily on already-configured firmware/next bridge behavior.
- Study notes: this file is more firmware service code than active display bridge logic. `lt8713sx_prepare_firmware_data()` and `lt8713sx_write_data()` define the flash layout assumptions: main firmware in first 64 KiB, then 12 KiB banks.
