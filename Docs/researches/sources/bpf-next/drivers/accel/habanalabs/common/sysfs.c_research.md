# Research: sources/bpf-next/drivers/accel/habanalabs/common/sysfs.c

Source group: `group-000981-d5d2b372ef05`
Grouped report: `Docs/researches/groups/group-000981-d5d2b372ef05_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/sysfs.c`
- Purpose: common sysfs ABI for device metadata, firmware versions, reset controls, power/frequency tuning, EEPROM exposure, and status reporting.
- Important symbols: the `DEVICE_ATTR_*` definitions, `bin_attr_eeprom`, `hl_sysfs_init`, `hl_sysfs_fini`, and helper show/store routines such as `clk_max_freq_mhz_*`, `max_power_*`, `soft_reset_store`, `hard_reset_store`.
- Dependencies/config: `hl_device_operational()`, firmware RPC helpers (`hl_fw_get/set_frequency`, `hl_fw_get/set_max_power`), `hl_device_reset()`, PCI identity from `struct pci_dev`, `asic_funcs->{add_device_attr,get_eeprom_data}`, and `asic_prop` / `cpucp_info` fields.
- Integration role: installs a common attribute group plus optional ASIC-populated clock/VRM groups and an optional inference-reset group.
- Risks: reset store handlers only validate that input parses; any valid integer triggers the reset. `clk_max_freq_mhz_store()` updates the cached value and calls firmware setter but ignores its return code. `eeprom_read_handler()` ignores the read `offset` and always fills `max_size`, which is unusual for `bin_attribute` semantics. `armcp_*` and `cpucp_*` version attributes read the same backing fields in this code.
- Study notes: the attribute set is mostly operational ABI. If reviewing user-visible compatibility, the sysfs filenames and formatting here are the stable surface.
