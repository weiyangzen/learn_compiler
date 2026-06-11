# Research: sources/bpf-next/drivers/acpi/spcr.c

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/spcr.c`
- Purpose: parses the ACPI SPCR table and converts it into Linux console/earlycon registration parameters.
- Important symbols/configuration: `acpi_parse_spcr()` derives UART driver name, I/O type, base address, and baud rate from SPCR fields; `qdf2400_erratum_44_present()` and `xgene_8250_erratum_present()` detect firmware/platform errata and alter console selection or access width handling; exported global `qdf2400_e44_present` is consumed by the UART driver side.
- Dependencies/integration: uses ACPI table retrieval, serial/console core (`setup_earlycon`, `add_preferred_console`), and architecture init code is expected to call this early once ACPI is selected.
- Risks/study notes: unsupported `interface_type` or bad baud/access-width encodings cause silent fallback or `-ENOENT`; `opts` is static and reused; SPCR revision >= 4 precise baud takes precedence, otherwise older enumerated baud codes are mapped.
