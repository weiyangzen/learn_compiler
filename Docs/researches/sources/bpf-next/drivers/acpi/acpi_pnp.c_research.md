# Research: sources/bpf-next/drivers/acpi/acpi_pnp.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_pnp.c`
- Purpose: large ACPI PNP-ID matcher used to classify certain ACPI nodes as PNP devices.
- Important symbols: giant `acpi_pnp_device_ids[]`, wildcard-aware `matching_id()`, `acpi_pnp_match()`, trivial attach callback, `acpi_is_pnp_device()`, and `acpi_pnp_init()`.
- Dependencies/integration: plugs into ACPI scan handling; other code can test `adev->handler == &acpi_pnp_handler` via `acpi_is_pnp_device()`.
- Risks/study notes: the matching logic only wildcards hexadecimal positions 3-6 via `X`, so list formatting matters. The file is mostly data; the main research value is understanding that ACPI PNP classification is table-driven here.
