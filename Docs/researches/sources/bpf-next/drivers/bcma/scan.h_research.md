# Research: sources/bpf-next/drivers/bcma/scan.h

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/bcma/scan.h`
Purpose: bitfield and base-address definitions for BCMA EROM scanning.

Important symbols/configuration: `BCMA_ADDR_BASE`, `BCMA_WRAP_BASE`, `SCAN_ER_*` entry tags, CIA/CIB field masks/shifts, address descriptor types/ports/sizes, and size descriptor masks.

Dependencies/integration: consumed directly by `scan.c` to parse component and address descriptors.

Risks: parsing correctness depends entirely on these masks/shifts; changing them would affect core discovery and MMIO mapping.

Study notes: `SCAN_ADDR_TYPE_{SLAVE,BRIDGE,SWRAP,MWRAP}` and the AG32/SZD cases explain most of `scan.c`’s control flow.
