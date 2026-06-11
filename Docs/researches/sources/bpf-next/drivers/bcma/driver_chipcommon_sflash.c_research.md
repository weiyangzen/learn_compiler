# Research: sources/bpf-next/drivers/bcma/driver_chipcommon_sflash.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/driver_chipcommon_sflash.c`
- Purpose: detect and describe ChipCommon-attached serial flash devices.
- Important symbols/config: global `bcma_sflash_dev` and resource, device tables for ST/SST/Atmel parts, `bcma_sflash_cmd()`, `bcma_sflash_init()`.
- Dependencies: ChipCommon flash control/data/address registers, platform-device infrastructure.
- Integration role: probes the flash ID over ChipCommon’s flash interface, fills size/block geometry into `cc->sflash`, and prepares a child platform device for later registration.
- Risks/study notes: mutable global platform-device/resource state again implies singleton assumptions; busy-wait command completion uses a fixed 1000-iteration loop and only logs on timeout; unsupported vendor/ID combinations return `-ENOTSUPP`.
