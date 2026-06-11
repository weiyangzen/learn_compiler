# Research: sources/bpf-next/arch/loongarch/include/asm/acpi.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/acpi.h`
Purpose: LoongArch ACPI interface declarations. Key items: ACPI-disable flags, `acpi_os_ioremap`, CPU-in-MADT helper, `MAX_CORE_PIC`, wakeup device/core-pic declarations, topology parser, suspend hooks, and `acpi_get_wakeup_address()` returning `loongarch_wakeup_start` when suspend is enabled. Dependencies/integration: binds ACPI core, SMP topology, and suspend/resume. Risks/study: many declarations rely on definitions outside this subset; the header shows LoongArch has custom MADT/Core PIC handling.
