# Research: sources/bpf-next/include/acpi/acnames.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acnames.h`
- Purpose: small namespace/constants header for common predefined ACPI method names and root-name encodings.
- Important symbols: string literals like `METHOD_NAME__HID`, `METHOD_NAME__CRS`, `METHOD_PATHNAME__PTS`, and encoded namespace constants such as `ACPI_ROOT_NAME`, `ACPI_UNKNOWN_NAME`, `ACPI_PREFIX_MIXED`, `ACPI_NS_ROOT_PATH`.
- Dependencies/integration: included very early by `acpi.h`; supports namespace walking, method lookup, and root-path comparisons without scattering literal AML names across code.
- Risks/study notes: constants are literal firmware-facing names, so typos would be semantically significant; note the difference between simple names (`"_STA"`) and rooted pathnames (`"\\_WAK"`).
