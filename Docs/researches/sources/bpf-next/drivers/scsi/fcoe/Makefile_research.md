# Research: sources/bpf-next/drivers/scsi/fcoe/Makefile

Source group: `group-003200-4b097870b141`
Grouped report: `Docs/researches/groups/group-003200-4b097870b141_research.md`

## `sources/bpf-next/drivers/scsi/fcoe/Makefile`
- Purpose: Kbuild fragment selecting FCoE objects.
- Important symbols/configuration: `obj-$(CONFIG_FCOE) += fcoe.o`, `obj-$(CONFIG_LIBFCOE) += libfcoe.o`, and `libfcoe-objs := fcoe_ctlr.o fcoe_transport.o fcoe_sysfs.o`.
- Dependencies: kernel Kbuild config symbols `CONFIG_FCOE` and `CONFIG_LIBFCOE`.
- Integration role: builds `fcoe.o` directly when the full FCoE driver is enabled, and separately assembles `libfcoe.o` from three component objects when the library layer is enabled.
- Risks: none visible beyond normal config coupling.
- Study notes: this file only expresses build composition; implementation details for the listed objects are outside the provided subset.
