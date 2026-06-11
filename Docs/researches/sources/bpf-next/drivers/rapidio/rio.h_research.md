# Research: sources/bpf-next/drivers/rapidio/rio.h

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/rapidio/rio.h`
- Purpose: internal RapidIO core header shared by the driver subset here.
- Important symbols: internal prototypes for scan/core helpers, exported sysfs group arrays, and the `RIO_GET_DID`/`RIO_SET_DID` macros that abstract 8-bit vs 16-bit system size encoding.
- Dependencies: includes `<linux/rio.h>` for public RapidIO types and constants; consumed by core, scan, and switch driver sources.
- Integration role: defines the internal contract between `rio.c`, `rio-scan.c`, switch families, and sysfs support.
- Risks: the DID macros are ABI-critical for config-space interpretation; any misuse of `size` changes routing and enumeration behavior across the whole subsystem.
- Study notes: this file is small but semantically important because it identifies which helpers are intended cross-file entrypoints versus private static routines.
