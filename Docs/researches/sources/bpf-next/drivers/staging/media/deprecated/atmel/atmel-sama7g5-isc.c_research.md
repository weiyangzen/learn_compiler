# Research: sources/bpf-next/drivers/staging/media/deprecated/atmel/atmel-sama7g5-isc.c

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/deprecated/atmel/atmel-sama7g5-isc.c`
SAMA7G5/XISC variant of the platform driver with its own format tables, gamma table, DPC/GAM/RLP behavior, optional `microchip,mipi-mode` DT handling, and a simpler clock model without ISPCK. It depends on the same shared base but changes offsets, DMA beat sizes, maximum dimensions, and some control defaults; integration role is the SAMA7G5-specific binder for the common ISC engine. Risks mirror SAMA5D2: CFA assignment for some 10-bit Bayer formats should be checked, and the driver’s supported pipeline mask intentionally omits some blocks described in the file header.
