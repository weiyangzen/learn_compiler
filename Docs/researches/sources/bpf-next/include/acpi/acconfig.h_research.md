# Research: sources/bpf-next/include/acpi/acconfig.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acconfig.h`
- Purpose: central ACPICA configuration/constants header, mostly compile-time defaults and subsystem limits rather than runtime logic.
- Important symbols: `ACPI_OS_NAME` is hardcoded to `"Microsoft Windows NT"` for firmware compatibility; cache-depth limits (`ACPI_MAX_*_CACHE_DEPTH`), timeout/loop bounds (`ACPI_MAX_SLEEP`, `ACPI_MAX_LOOP_TIMEOUT`), buffer sizes (`ACPI_SMBUS_BUFFER_SIZE`, `ACPI_IPMI_BUFFER_SIZE`, `ACPI_MAX_GSBUS_BUFFER_SIZE`), and feature switches `ACPI_CHECKSUM_ABORT` / `ACPI_REDUCED_HARDWARE`.
- Dependencies/integration: consumed widely through `acpixf.h`; values here shape allocator sizing, interpreter limits, table scanning, serial protocol buffers, and debugger command buffers.
- Risks/study notes: these are ABI-adjacent behavioral constants, so changing them can alter firmware compatibility or compiled feature surface; note the split between static build option `ACPI_REDUCED_HARDWARE` here and runtime reduced-hardware state exposed elsewhere.
