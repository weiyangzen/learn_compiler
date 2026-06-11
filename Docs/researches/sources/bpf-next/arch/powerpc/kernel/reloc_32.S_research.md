# Research: sources/bpf-next/arch/powerpc/kernel/reloc_32.S

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/reloc_32.S`
Purpose: self-relocation routine for 32-bit PowerPC kernels, applying dynamic RELA relocations before normal execution.

Important symbols/configuration: `_GLOBAL(relocate)` scans `.dynamic` for `DT_RELA`, `DT_RELASZ`, and `DT_RELAENT`; supports `R_PPC_RELATIVE`, `R_PPC_ADDR16_LO`, `R_PPC_ADDR16_HI`, and `R_PPC_ADDR16_HA`; computes runtime-to-link and final relocation offsets, applies patches, and flushes dcache/icache for modified instructions.

Dependencies/integration: used during early relocated boot before full runtime is available; references linker-defined symbols like `__dynamic_start`, `__rela_dyn_start`, `__dynamic_symtab`, and `_stext`.

Risks: only a narrow relocation subset is supported; symbol handling contains a GNU ld local-symbol workaround; instruction/data cache maintenance is mandatory and architecture-sensitive.

Study notes: this file explains why early boot code avoids assumptions about final link addresses on PPC32.
