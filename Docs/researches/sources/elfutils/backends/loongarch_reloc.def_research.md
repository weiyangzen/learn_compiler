# Research: sources/elfutils/backends/loongarch_reloc.def

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/loongarch_reloc.def`
Purpose: relocation manifest for LoongArch. Important config: includes runtime relocations (`RELATIVE`, `JUMP_SLOT`, TLS, `IRELATIVE`) and a large set of static relocation-expression/SOP forms, relaxations, ULEB128 edits, and TLS descriptor variants. Integration role: generated relocation naming/validation backbone for the LoongArch backend; risk is breadth, since assembler/linker evolution around SOP and relaxation relocs can easily outgrow static tables.
