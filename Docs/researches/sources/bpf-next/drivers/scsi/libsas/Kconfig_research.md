# Research: sources/bpf-next/drivers/scsi/libsas/Kconfig

Source group: `group-003218-c25f33eab426`
Grouped report: `Docs/researches/groups/group-003218-c25f33eab426_research.md`

## `sources/bpf-next/drivers/scsi/libsas/Kconfig`
- Purpose: Kconfig surface for `libsas`.
- Important configuration:
  - `SCSI_SAS_LIBSAS`: tristate master option, depends on `SCSI`, selects `SCSI_SAS_ATTRS`.
  - `SCSI_SAS_ATA`: enables ATA/STP support inside libsas; requires `SCSI_SAS_LIBSAS` and a compatible `ATA` build mode, selects `SATA_HOST`.
  - `SCSI_SAS_HOST_SMP`: enables SMP interpretation for SAS hosts, default `y`.
- Dependencies/integration:
  - `SCSI_SAS_ATA` gates compilation of SATA-facing code like `sas_ata.c`.
  - `SCSI_SAS_HOST_SMP` gates host-side SMP responder support like `sas_host_smp.c`.
- Risks:
  - Build-mode dependency `ATA = y || ATA = SCSI_SAS_LIBSAS` is subtle; mismatched built-in/module combinations would otherwise break linkage.
- Study notes:
  - This file is the feature matrix for the rest of the `libsas` directory.
