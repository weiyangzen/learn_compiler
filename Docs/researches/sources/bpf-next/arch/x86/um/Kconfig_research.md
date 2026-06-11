# Research: sources/bpf-next/arch/x86/um/Kconfig

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/Kconfig`
Purpose: defines UML x86 architecture Kconfig options and 32/64-bit split. Important symbols/config: `UML_X86`, `64BIT`, `X86_32`, `X86_64`, `ARCH_HAS_SC_SIGNALS`, architecture selects. Dependencies: `arch/x86/Kconfig.cpu`, host subarch string. Integration role: drives all later `BITS` and feature-specific build paths. Risks/study notes: 64-bit default depends on `SUBARCH`, not runtime probing.
