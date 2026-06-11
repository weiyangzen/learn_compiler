# Research: sources/bpf-next/drivers/bcma/driver_chipcommon_nflash.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/driver_chipcommon_nflash.c`
- Purpose: initialize BCMA ChipCommon NAND-flash metadata and prepare a NAND platform device.
- Important symbols/config: global `bcma_nflash_dev`, alternate name `bcma_brcmnand`, `bcma_nflash_init()`, `probes[] = { "bcm47xxpart", NULL }`.
- Dependencies: ChipCommon capability/status bits, `brcmnand` platform data, platform-device infrastructure.
- Integration role: identifies supported NAND-boot configurations and fills `cc->nflash` plus platform-device state for later registration.
- Risks/study notes: uses a mutable global `platform_device` and mutates its `.name`/`.dev.platform_data`, so multiple BCMA instances would share that state; support is restricted to specific chip/revision combinations.
