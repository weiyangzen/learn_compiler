# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_init.c

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_init.c`
Purpose: module entry/exit, PCI probe/remove, SCSI/libsas registration, BAR mapping, cache creation, sysfs attributes, and BIOS flash update control. Important symbols are `aic94xx_sht`, `aic94xx_transport_functions`, `asd_pci_probe`, `asd_pci_remove`, `asd_register_sas_ha`, `asd_map_ha`, the `use_msi` module param, and sysfs handlers like `asd_store_update_bios`. Dependencies are PCI/SCSI/libsas transport glue plus firmware and flash helpers; integration role is the user-visible kernel driver shell around the lower-level hardware and SCB code. Major risks: the BIOS update parser uses `sscanf("%s %s", ...)` over sysfs input and then prefix-matches with `memcmp(..., strlen(cmd_ptr))`, which is fragile and can mis-accept partial commands; teardown sequencing is careful about `tasklet_kill`, but error unwinds still rely on many partially initialized fields being NULL-safe.
