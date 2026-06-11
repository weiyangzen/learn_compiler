# Research: sources/bpf-next/drivers/misc/eeprom/m24lr.c

Source group: `group-002303-2c595d534865`
Grouped report: `Docs/researches/groups/group-002303-2c595d534865_research.md`

## `sources/bpf-next/drivers/misc/eeprom/m24lr.c`
- Purpose: I2C/regmap/nvmem driver for ST M24LR RFID/NFC EEPROM chips, exposing EEPROM contents through `nvmem` and control-sector state through sysfs attributes and a binary `sss` file.
- Important symbols: chip descriptor `struct m24lr_chip`, runtime state `struct m24lr`, control regmap config `m24lr_ctl_regmap_conf`, retry helpers `m24lr_regmap_read()` / `m24lr_regmap_write()`, `m24lr_nvmem_{read,write}()`, password helper `m24lr_write_pass()`.
- Dependencies/config: two I2C addresses are expected from `"reg"`; the main client serves control registers and a dummy I2C client serves EEPROM; chip parameters come from OF/I2C/ACPI match data; `ATTRIBUTE_GROUPS(m24lr_ctl_dev)` exports `unlock`, `new_pass`, `uid`, and `total_sectors`.
- Integration role: `m24lr_probe()` builds two regmaps, registers an EEPROM `nvmem` provider, creates a bin attribute for the system sector (`sss`), and probes the device by reading the UID register at offset `2324`.
- Risks: `m24lr_write()` uses `buf + offset` while `offset` is the target device address, so nonzero writes will index past the caller’s buffer; `bin_attr_sss` is a global static whose `size` and `private` fields are rewritten per probe, which is unsafe for multiple devices; `m24lr_probe()` returns before removing `sss` only on UID-read failure, but device attributes are otherwise globally shared.
- Study notes: page handling is intentional and chip-driven (`page_size = 4` on all visible variants); control-sector reads use little-endian helpers via `m24lr_read_reg_le()`, while password writes use a specific duplicated big-endian wire format.
