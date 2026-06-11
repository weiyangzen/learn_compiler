# Research: sources/bpf-next/drivers/bcma/driver_chipcommon_pflash.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/driver_chipcommon_pflash.c`
- Purpose: initialize metadata for ChipCommon-attached parallel flash.
- Important symbols/config: global `bcma_pflash_dev`, static `physmap_flash_data` and `resource`, `bcma_pflash_init()`.
- Dependencies: MTD physmap platform data, BCMA flash config registers/constants.
- Integration role: determines bus width and physical resource range so the generic physmap-flash driver can later bind.
- Risks/study notes: resource/data are global mutable objects, so the setup is effectively singleton-style rather than per-bus-instance.
