# Research: sources/bpf-next/drivers/scsi/smartpqi/Kconfig

Source group: `group-003278-4690b217f117`
Grouped report: `Docs/researches/groups/group-003278-4690b217f117_research.md`

## `sources/bpf-next/drivers/scsi/smartpqi/Kconfig`
Purpose: Kconfig entry that enables the Microchip PQI SCSI driver as `CONFIG_SCSI_SMARTPQI`.

Important symbols/configuration: `tristate "Microchip PQI Driver"`, depends on `PCI && SCSI && !S390`, and selects `SCSI_SAS_ATTRS` plus `RAID_ATTRS`. Help text states the module name is `smartpqi` and points users to `Documentation/scsi/smartpqi.rst`.

Dependencies/integration: this config gate controls whether the `smartpqi` objects in the local Makefile are built and ensures SAS/RAID attribute support is present.

Risks/study notes: the help text explicitly warns that `aacraid` will not manage these controllers, so configuration conflicts are operational rather than code-level. `!S390` is an architecture exclusion worth preserving if touching portability/build logic.
