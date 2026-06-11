# Research: sources/bpf-next/drivers/scsi/mpt3sas/Kconfig

Source group: `group-003239-bc1458120db7`
Grouped report: `Docs/researches/groups/group-003239-bc1458120db7_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/Kconfig`
Purpose: Kconfig entry points for building the `mpt3sas` SCSI/SAS host driver and tuning its scatter-gather limits.

Important symbols/configuration: `SCSI_MPT3SAS` is the main tristate, gated by `PCI && SCSI`, and it selects `SCSI_SAS_ATTRS`, `RAID_ATTRS`, and `IRQ_POLL`. `SCSI_MPT2SAS_MAX_SGE` and `SCSI_MPT3SAS_MAX_SGE` are integer tuning knobs with range `16..256` and default `128`. `SCSI_MPT2SAS` is a legacy compatibility symbol that simply selects `SCSI_MPT3SAS`.

Dependencies: kernel Kconfig infrastructure plus the SAS/RAID attribute and IRQ polling subsystems selected here.

Integration role: this file determines whether the driver is compiled as built-in/module and exposes per-generation SG-entry limits that likely shape queue/request sizing elsewhere in the driver.

Risks: SG limit tuning trades memory footprint against I/O scatter-gather capacity; lowering it can reduce per-controller memory but may constrain large I/O segmentation. The legacy `SCSI_MPT2SAS` alias preserves old configs but can hide the fact that the actual built driver is `mpt3sas`.

Study notes: both “MPT2SAS” and “MPT3SAS” max-SGE options live under the same driver symbol, so this tree keeps compatibility/per-generation tuning in Kconfig rather than splitting build targets.
