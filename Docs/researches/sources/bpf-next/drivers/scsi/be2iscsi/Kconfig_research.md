# Research: sources/bpf-next/drivers/scsi/be2iscsi/Kconfig

Source group: `group-003180-a59c6526dedd`
Grouped report: `Docs/researches/groups/group-003180-a59c6526dedd_research.md`

## `sources/bpf-next/drivers/scsi/be2iscsi/Kconfig`
Purpose: Kconfig entry enabling the Emulex/Broadcom BladeEngine 2 iSCSI driver.

Important symbols/configuration:
- `config BE2ISCSI`
- `tristate`, so it can be built-in, module, or disabled.
- Depends on `PCI && SCSI && NET`.
- Selects `SCSI_ISCSI_ATTRS`, `ISCSI_BOOT_SYSFS`, and `IRQ_POLL`.

Dependencies:
- Hard dependency on PCI transport and both storage/network stacks.
- `IRQ_POLL` selection matches the driver’s use of interrupt polling objects.

Integration role:
- Build-time gate for all `drivers/scsi/be2iscsi/*` sources.

Risks:
- `select` forces supporting subsystems on; kernel integrators need to account for that footprint.

Study notes:
- This file is the top-level feature switch; check it before following build/link relationships.
