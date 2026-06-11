# Research: sources/bpf-next/include/acpi/actbl1.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/actbl1.h`
- Purpose: extended ACPI table catalog for device drivers and tooling, not just ACPICA core, covering many modern platform tables and their subtables.
- Important symbols: signature macros for many tables (`AEST`, `ASF!`, `CEDT`, `DBG2`, `DMAR`, `HEST`, `HMAT`, etc.); common subtable headers (`acpi_subtable_header`, `acpi_whea_header`, `acpi_cedt_header`, `acpi_dmar_header`, `acpi_hest_header`); large families of packed structs for ASPT, ASF, BERT, BGRT, BOOT, CDAT, CEDT/CXL, CPEP, CSRT, DBG2/DBGP, DMAR, DRTM, DTPR, ECDT, EINJ, ERST, FPDT/S3PT, GTDT, HEST, HMAT, HPET, and IBFT.
- Dependencies/integration: included by `actbl.h`; these definitions back table parsers, low-level drivers, and disassembler support for non-core ACPI tables.
- Risks/study notes: this header is dense with variable-length subtables and bitmask-heavy register layouts, especially WHEA/CXL/DMAR/DTPR areas; packed layout is mandatory; for research, group tables by domain (error handling, debug ports, DMA remapping, CXL/memory topology) rather than reading linearly.
