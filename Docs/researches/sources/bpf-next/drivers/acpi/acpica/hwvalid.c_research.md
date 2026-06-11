# Research: sources/bpf-next/drivers/acpi/acpica/hwvalid.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/hwvalid.c`
- Purpose: validates AML-triggered I/O port accesses against a protected-port policy, then fronts OS port I/O helpers.
- Important symbols: static `acpi_protected_ports[]`, `acpi_hw_validate_io_request`, `acpi_hw_read_port`, `acpi_hw_write_port`, `acpi_hw_validate_io_block`.
- Important configuration: port legality depends on `acpi_gbl_osi_data` for Windows-compatibility gating and on `acpi_gbl_truncate_io_addresses` for 16-bit truncation.
- Dependencies: OSL port access via `acpi_os_read_port`/`acpi_os_write_port`; status/trace macros; `struct acpi_port_info`.
- Integration role: central safety/compatibility layer for system I/O space accesses initiated through ACPICA.
- Risks: validation supports only 8/16/32-bit widths; partial byte fallback silently skips illegal bytes to mimic other implementations; address truncation can mask caller bugs; table order is assumed.
- Study notes: overlap detection covers all four interval-overlap cases; ports beyond the last protected entry short-circuit to success; block validation just iterates request validation register-by-register.
