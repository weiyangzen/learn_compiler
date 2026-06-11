# Research: sources/bpf-next/arch/loongarch/Kconfig

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/Kconfig`
Purpose: main LoongArch architecture configuration. Key items: selects a large set of generic kernel capabilities, defines 32/64-bit kernel choice, page-table layout choices, command-line behavior, firmware/ACPI/EFI/SMP/NUMA/KASLR/toolchain features, alignment policy, and many architecture capability booleans. Dependencies/integration: this is the architectural feature contract for the entire LoongArch port and drives `Makefile` flags such as page size and strict alignment. Risks/study: several options materially affect ABI/build code generation (`32BIT` vs `64BIT`, page-table layout, `ARCH_IOREMAP`, `ARCH_STRICT_ALIGN`, `RELOCATABLE`, `PARAVIRT`).
