# Research: sources/bpf-next/drivers/scsi/libsas/Makefile

Source group: `group-003218-c25f33eab426`
Grouped report: `Docs/researches/groups/group-003218-c25f33eab426_research.md`

## `sources/bpf-next/drivers/scsi/libsas/Makefile`
- Purpose: object composition for `libsas`.
- Important configuration:
  - Base `libsas.o` is assembled from `sas_init.o`, `sas_phy.o`, `sas_port.o`, `sas_event.o`, `sas_discover.o`, `sas_expander.o`, `sas_scsi_host.o`, `sas_task.o`.
  - Conditional objects: `sas_ata.o` under `CONFIG_SCSI_SAS_ATA`, `sas_host_smp.o` under `CONFIG_SCSI_SAS_HOST_SMP`.
  - `ccflags-y := -DDEBUG -I$(srctree)/drivers/scsi` enables debug code and internal include reach.
- Dependencies/integration:
  - The `-I$(srctree)/drivers/scsi` include path explains local use of internal SCSI headers in the nearby sources.
- Risks:
  - `-DDEBUG` at directory scope means debug-only codepaths/macros may be compiled broadly for libsas.
- Study notes:
  - Manifest order roughly matches the runtime layering: event/discovery/expander/ATA extensions.
