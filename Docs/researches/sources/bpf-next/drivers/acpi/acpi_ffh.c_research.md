# Research: sources/bpf-next/drivers/acpi/acpi_ffh.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_ffh.c`
- Purpose: installs the ACPI Fixed Function Hardware OperationRegion handler and delegates actual work to architecture-provided hooks.
- Important symbols: weak hooks `acpi_ffh_address_space_arch_setup()` and `acpi_ffh_address_space_arch_handler()`, generic wrappers `acpi_ffh_address_space_setup()/handler()`, and `acpi_init_ffh()`.
- Dependencies/integration: ties ACPICA address-space handling to arch code via the `ACPI_ADR_SPACE_FIXED_HARDWARE` handler.
- Risks/study notes: the generic layer is intentionally thin. If no architecture overrides the weak symbols, all operations return `-EOPNOTSUPP`; debugging usually has to continue in arch-specific code, not here.
