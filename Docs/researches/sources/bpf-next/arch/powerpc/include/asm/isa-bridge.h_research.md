# Research: sources/bpf-next/arch/powerpc/include/asm/isa-bridge.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/isa-bridge.h`
- Purpose: ISA bridge helper declarations, mainly for PPC64.
- Important symbols: `isa_bridge_find_early()`, `isa_bridge_init_non_pci()`, `isa_vaddr_is_ioport()`.
- Dependencies/integration: PPC64 helper checks addresses against `ISA_IO_BASE`/`ISA_IO_END`; PPC32 version is a stub returning 0.
- Risks/study notes: address classification is architecture-specific and build-specific; callers must not assume it exists on PPC32.
