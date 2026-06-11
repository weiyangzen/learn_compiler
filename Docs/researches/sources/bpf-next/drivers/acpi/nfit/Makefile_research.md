# Research: sources/bpf-next/drivers/acpi/nfit/Makefile

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/nfit/Makefile`
- Purpose: object composition for the NFIT driver.
- Important symbols/config: `nfit.o` is built from `core.o` and `intel.o`, with `mce.o` added only under `CONFIG_X86_MCE`.
- Dependencies: `CONFIG_ACPI_NFIT` gates the entire target; `CONFIG_X86_MCE` adds x86 machine-check integration.
- Integration role: shows NFIT is a multi-object module with a generic core, Intel-specific logic, and optional MCE support.
- Risks: none in logic here, but build composition implies architecture-conditional behavior that matters when tracing runtime features.
- Study notes: use this file as the high-level map before opening NFIT implementation files.
