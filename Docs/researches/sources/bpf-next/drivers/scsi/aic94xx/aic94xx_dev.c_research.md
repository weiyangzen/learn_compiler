# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_dev.c

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_dev.c`
Purpose: DDB lifecycle management for discovered SAS/SATA devices, including allocation, initialization, teardown, and SATA/PM-specific auxiliary DDBs. Important symbols are `asd_get_ddb`/`asd_free_ddb`, `asd_init_target_ddb`, `asd_init_sata_pm_ddb`, `asd_init_sata_pm_port_ddb`, `asd_set_dmamode`, and the large set of `offsetof(...)` constants that encode the hardware DDB layout. Dependencies are `aic94xx_reg.h` site-access helpers plus libsas `domain_device` typing; integration role is the `lldd_dev_found`/`lldd_dev_gone` backend registered in `aic94xx_init.c`. Major risk: `asd_init_sata_pm_port_ddb()` never stores the newly allocated `ddb` into `dev->lldd_dev` before calling helpers such as `asd_set_ddb_type()` and `asd_init_sata()`, so those helpers appear to act on the wrong DDB handle; more broadly, correctness depends on packed layout offsets staying exactly aligned with `aic94xx_sas.h`.
