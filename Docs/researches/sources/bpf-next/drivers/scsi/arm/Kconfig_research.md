# Research: sources/bpf-next/drivers/scsi/arm/Kconfig

Source group: `group-003178-5ebd9203f8e5`
Grouped report: `Docs/researches/groups/group-003178-5ebd9203f8e5_research.md`

## `sources/bpf-next/drivers/scsi/arm/Kconfig`
Kconfig menu for ARM/Acorn-specific SCSI drivers. It exposes build-time switches for individual expansion-card drivers and one feature toggle for synchronous transfers.

Important symbols/configuration:
- Driver options: `SCSI_ACORNSCSI_3`, `SCSI_ARXESCSI`, `SCSI_CUMANA_1`, `SCSI_CUMANA_2`, `SCSI_EESOXSCSI`, `SCSI_POWERTECSCSI`, `SCSI_OAK1`.
- `SCSI_ACORNSCSI_SYNC` is a bool subordinate to `SCSI_ACORNSCSI_3`; it enables SCSI-2 synchronous negotiation in the Acorn driver.
- Some legacy drivers `select SCSI_SPI_ATTRS`, which matters for transport-class exposure.
- A comment explicitly marks some drivers as “not fully supported”.

Dependencies and integration role:
- All entries depend on `ARCH_ACORN && SCSI`, so this directory is architecture-gated.
- This file controls which objects in the sibling `Makefile` are compiled.

Risks:
- Feature behavior differs materially when `SCSI_ACORNSCSI_SYNC` is off; the driver source has conditional protocol handling around it.
- “Not fully supported” is documentation only; no extra guardrails exist in build logic.

Study notes:
- Map each symbol directly to `drivers/scsi/arm/Makefile` to see object composition.
- For `acornscsi.c`, `CONFIG_SCSI_ACORNSCSI_SYNC` changes message negotiation behavior and reporting strings.
