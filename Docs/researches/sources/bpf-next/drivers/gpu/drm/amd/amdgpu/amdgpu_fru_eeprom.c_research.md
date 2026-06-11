# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fru_eeprom.c

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fru_eeprom.c`
- Purpose: reads FRU EEPROM product information for supported server-class GPUs and exposes selected fields via sysfs.
- Important symbols/config: `is_fru_eeprom_supported()` gates support by SR-IOV/APU status, MP1 IP version, ASIC type, and VBIOS part-number string matching; it also selects one of several FRU EEPROM base addresses.
- Parsing logic: `amdgpu_fru_get_product_info()` allocates `adev->fru_info`, seeds `serial` from `unique_id`, reads the IPMI common header, validates version and checksum, locates the Product Info Area, validates it, then extracts manufacturer, product name, product number, serial, and optional FRU file ID fields.
- Dependencies: generic EEPROM transport via `amdgpu_eeprom_read()`, AMDGPU I2C setup, AtomBIOS context for `vbios_pn`, and sysfs helpers.
- Sysfs role: `amdgpu_fru_sysfs_init()` registers read-only files `product_name`, `product_number`, `serial_number`, `fru_id`, and `manufacturer`; `fini()` removes them.
- Risks/study notes: support detection is heuristic and string-based, not dynamic hardware discovery. Field parsing trusts FRU field ordering and length bytes; bounds checks are present but partial-field FRUs can truncate extraction silently.
