# Research: sources/bpf-next/drivers/acpi/arm64/init.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/init.c`
- Purpose: top-level ARM64 ACPI architecture init dispatcher for optional subsystems in this directory.
- Important symbols/configuration: `acpi_arch_init()`.
- Dependencies: `init.h` declarations and Kconfig/`IS_ENABLED()` gates.
- Integration role: calls AGDI, APMT, IORT, and AMBA initializers in that order when the corresponding features are built.
- Risks: only features listed here run from this hook; GTDT and MPAM use their own initcall paths elsewhere.
- Study notes: this file is intentionally tiny; the real subsystem lifecycles are split between this dispatcher and each file’s own initcall strategy.
