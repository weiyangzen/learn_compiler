# Research: sources/bpf-next/arch/hexagon/kernel/module.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/module.c`
Purpose: Hexagon ELF module relocation support. Key items: `module_frob_arch_sections()` warns about `.plt/.got.plt/.rela.plt`; `apply_relocate_add()` handles `R_HEXAGON_B22_PCREL`, `HI16`, `LO16`, `32`, and `32_PCREL`, rejecting GOT/PLT and unknown relocation types. Dependencies/integration: part of the kernel module loader. Risks/study: branch relocation range is validated; modules built with shared-library style PLT/GOT are effectively unsupported.
