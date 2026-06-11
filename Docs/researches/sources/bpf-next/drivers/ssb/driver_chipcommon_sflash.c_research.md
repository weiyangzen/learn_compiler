# Research: sources/bpf-next/drivers/ssb/driver_chipcommon_sflash.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/driver_chipcommon_sflash.c`
- Purpose: ChipCommon serial flash detection and minimal platform-device preparation.
- Important symbols: static flash descriptor tables for ST/SST/Atmel parts, `ssb_sflash_cmd`, `ssb_sflash_init`, and global `ssb_sflash_dev`/`ssb_sflash_resource`.
- Dependencies/integration: called by `ssb_mips_flash_detect`; uses ChipCommon flash control/address/data registers to probe IDs, fills `bus->mipscore.sflash`, and prepares a platform device later registered from `main.c`.
- ABI/binding details: platform device name is `"ssb_sflash"` and the resource starts at `SSB_FLASH2`; device `platform_data` points at the discovered `struct ssb_sflash`.
- Risks: flash support is whitelist-based and limited; unsupported IDs return `-ENOTSUPP`. Global platform-device objects imply a singleton-ish design, which is simple but potentially awkward for multiple buses/instances.
- Study notes: this file detects hardware only; actual registration is deliberately deferred because early boot cannot safely allocate device-private state.
