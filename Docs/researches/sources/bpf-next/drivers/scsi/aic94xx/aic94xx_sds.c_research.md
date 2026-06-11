# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_sds.c

Source group: `group-003177-cf7d963c06e8`
Grouped report: `Docs/researches/groups/group-003177-cf7d963c06e8_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_sds.c`
- Purpose: hardware-side persistence layer for Adaptec aic94xx, covering OCM discovery/init and flash discovery/read/write/erase, then projecting that data into `asd_ha_struct.hw_prof`.
- Important symbols: packed OCM directory structs (`asd_ocm_dir`, `asd_ocm_dir_ent`), flash directory/manufacturing structs (`asd_flash_dir`, `asd_manuf_sec`, `asd_manuf_phy_param`, `asd_ctrla_phy_settings`), and helpers such as `asd_read_ocm()`, `asd_read_flash()`, `asd_write_flash_seg()`, `asd_check_flash_type()`.
- Dependencies: heavy reliance on register/MMIO helpers from `aic94xx_reg.h`/driver core (`asd_read_reg_*`, `asd_write_reg_*`, `asd_read_ocm_byte`, `asd_write_ocm_dword`), PCI config-space access, endian helpers, kernel allocators, and hardware profile fields under `asd_ha->hw_prof`.
- Integration role: boot-time capability discovery. OCM parsing supplies BIOS and UE metadata; flash parsing supplies SAS address, board serial, PHY enablement/default tuning, and CTRL-A PHY settings that later sequencer and PHY setup code consume.
- Risks: structure parsing trusts firmware/flash layout and uses flexible linked offsets with minimal bounds validation; checksum failure in `asd_validate_ms()` only logs and still returns success; several defaults are synthesized silently when sections are missing; some raw casts (`*(u64 *)pe->sas_addr`) assume alignment/endianness properties.
- Study notes: follow the flow `asd_read_ocm()` -> `asd_get_bios_chim()` and `asd_read_flash()` -> `asd_process_ms()` -> `asd_process_ctrl_a_user()`. The flash programming path is separate and keyed by `FLASH_METHOD_A/B`, with device ID probing deciding unlock/write/erase command sequences.
