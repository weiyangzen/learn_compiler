# Research: sources/bpf-next/drivers/scsi/qedi/Kconfig

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/Kconfig`
Purpose: kernel build configuration entry for the QEDI iSCSI initiator offload driver.

Important symbols/configuration:
- `config QEDI` is `tristate`.
- Hard deps: `PCI && SCSI && UIO`, plus `QED`.
- Selected helpers/features: `SCSI_ISCSI_ATTRS`, `QED_LL2`, `QED_OOO`, `QED_ISCSI`, `ISCSI_BOOT_SYSFS`.

Dependencies:
- Requires the QED core and UIO support, implying both kernel-space offload and user-visible control/memory mapping pieces.

Integration role:
- Enables the full `qedi` module build and ensures prerequisite QED/iSCSI support is pulled in.

Risks:
- UIO dependency is mandatory, so platforms disabling UIO cannot build this driver even if core iSCSI offload is desired.

Study notes:
- `select QED_LL2` is important: much of the visible code assumes LL2 is available for control/receive paths.
