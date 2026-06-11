# Research: sources/bpf-next/drivers/scsi/hisi_sas/Makefile

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/hisi_sas/Makefile`
Purpose: object composition for the HiSilicon SAS driver. Important symbols/config: `hisi_sas_main.o` plus v1/v2 hardware files under `CONFIG_SCSI_HISI_SAS`, and v3 PCI hardware under `CONFIG_SCSI_HISI_SAS_PCI`. Dependencies/integration: shows that `hisi_sas_main.c` is the shared transport/core layer and hardware generations are split into separate compilation units not shown here. Risks/study notes: build matrix matters when tracing symbol providers such as `hw_init`, `soft_reset`, and debugfs snapshots.
