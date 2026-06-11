# Research: sources/bpf-next/drivers/acpi/acpica/utstrtoul64.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utstrtoul64.c`
Purpose: top-level ACPICA string-to-unsigned-integer APIs for full 64-bit parsing, plus spec-specific implicit/explicit runtime conversions.

Important symbols/configuration: `acpi_ut_strtoul64`, `acpi_ut_implicit_strtoul64`, and `acpi_ut_explicit_strtoul64`. Base detection differs by API: full parser supports octal/decimal/hex, implicit conversion is hex-only, explicit conversion is decimal-or-`0x`-hex.

Dependencies/integration: delegates digit handling to `utstrsuppt.c` helpers and temporarily overrides `acpi_gbl_integer_bit_width` to force 64-bit parsing in `acpi_ut_strtoul64`. This is consumed by iASL, interpreter coercions, debugger input, and some table-address parsing.

Risks: `acpi_ut_strtoul64` mutates a global width variable during conversion, so it assumes no concurrent conflicting use. Runtime implicit/explicit converters intentionally ignore overflow/status and truncate per ACPICA policy, which matters for callers expecting strict validation.

Study notes: the three entry points embody different ACPI semantic layers; do not treat them as interchangeable just because all return integers.
