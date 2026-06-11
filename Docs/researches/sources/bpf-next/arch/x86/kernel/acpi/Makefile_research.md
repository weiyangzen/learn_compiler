# Research: sources/bpf-next/arch/x86/kernel/acpi/Makefile

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/Makefile`
Purpose: build manifest for x86 ACPI arch support. Important symbols/config: `obj-$(CONFIG_ACPI) += boot.o`, sleep/APEI/CPPC/MADT conditionals, and `ifneq ($(CONFIG_ACPI_PROCESSOR),)` gating `cstate.o`. Dependencies/integration: wires ACPI arch pieces into the x86 build based on config. Risks/study notes: useful for scoping which ACPI codepaths even exist in a given configuration.
