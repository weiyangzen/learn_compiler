# Research: sources/bpf-next/drivers/cdx/controller/mcdi_functions.h

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/controller/mcdi_functions.h`
- Purpose: declarations and API comments for the CDX-specific MCDI wrapper layer.
- Important symbols: prototypes for enumeration, reset, bus enable/disable, bus-master, MSI enable, and MSI message programming helpers.
- Dependencies: `linux/cdx/mcdi.h`, `mcdid.h`, internal `../cdx.h`.
- Integration role: consumed by controller logic and private headers.
- Risks: comments are helpful but not always precise; for example some return descriptions are generic and do not mention protocol-version assumptions.
- Study notes: use as the index into `mcdi_functions.c` rather than as a standalone spec.
