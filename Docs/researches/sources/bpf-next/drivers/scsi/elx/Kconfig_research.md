# Research: sources/bpf-next/drivers/scsi/elx/Kconfig

Source group: `group-003195-9e6c64c68e60`
Grouped report: `Docs/researches/groups/group-003195-9e6c64c68e60_research.md`

## `sources/bpf-next/drivers/scsi/elx/Kconfig`
- Purpose: Kconfig entry for Broadcom/Emulex `efct` Fibre Channel target driver.
- Important symbol: `SCSI_EFCT` tristate.
- Dependencies/selects: requires `PCI`, `SCSI`, `TARGET_CORE`, `SCSI_FC_ATTRS`; selects `CRC_T10DIF`.
- Integration role: gates building the target-mode FC stack under `drivers/scsi/elx/`.
- Risks: target-mode only; enabling requires several storage-target subsystems.
- Study notes: this is build metadata; runtime architecture is in `efct_driver.c` and companion objects.
