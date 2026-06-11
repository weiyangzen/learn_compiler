# Research: sources/bpf-next/drivers/scsi/zalon.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/scsi/zalon.c`
- Purpose: thin PA-RISC frontend that resets/configures HP Zalon hardware and then hands most SCSI work to the generic `ncr53c8xx` core.
- Key symbols/config: `zalon720_chip` describes chip capabilities; `zalon_probe()` programs reset/interrupt registers, populates `struct ncr_device`, calls `ncr_attach()`, then registers IRQ and SCSI host.
- Dependencies/integration: depends on PA-RISC GSC bus/IRQ support and the NCR 53c8xx subsystem (`ncr_attach`, `ncr53c8xx_intr`, `ncr53c8xx_release`).
- Risks: `ioremap()` result is used without a NULL check; the mapped Zalon register window is not visibly unmapped on remove/failure in this file; version-specific quirks are only logged, not handled.
- Study notes: this file is mostly board glue; real protocol/queueing logic lives in the NCR core, not here.
