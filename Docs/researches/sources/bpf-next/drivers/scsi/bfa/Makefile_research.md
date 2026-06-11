# Research: sources/bpf-next/drivers/scsi/bfa/Makefile

Source group: `group-003181-136186e18407`
Grouped report: `Docs/researches/groups/group-003181-136186e18407_research.md`

## `sources/bpf-next/drivers/scsi/bfa/Makefile`
This Makefile builds the separate `bfa` Fibre Channel driver object when `CONFIG_SCSI_BFA_FC` is enabled.

- Purpose:
  aggregate the `bfa.o` composite object from adapter, IOC, hardware, FCS, FCP, and service-layer source files.
- Important configuration:
  `obj-$(CONFIG_SCSI_BFA_FC) := bfa.o` is the single Kbuild gate.
  `bfa-y` lists all translation units linked into that object.
- Dependencies/integration role:
  pure Kbuild metadata; it does not reference the `be2iscsi` sources directly, but shows this repository area contains multiple Broadcom/Emulex storage drivers under `drivers/scsi/`.
- Risks and study notes:
  no logic here, but file order can still matter for link-time symbol resolution and for understanding which implementation files belong to the `bfa` module.
