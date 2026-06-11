# Research: sources/bpf-next/drivers/mtd/maps/pismo.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/pismo.c`
- I2C EEPROM-based discovery driver for PISMO memory modules. It reads a packed EEPROM layout (`struct pismo_eeprom` / `struct pismo_cs_block`), decodes per-chip-select memory type/width/size, and spawns child platform devices such as `"physmap-flash"` and `"mtd-ram"`.
- Dependencies are I2C, platform devices, and the child drivers’ platform-data ABIs (`physmap_flash_data`, `platdata_mtd_ram`). A visible risk is that `pdata` is optional only for VPP hookup, but later `pismo_probe()` unconditionally uses `pdata->cs_addrs[i]`, so absent platform data would lead to a null dereference.
