# Research: sources/binutils-gdb/include/elf/csky.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/csky.h`
Purpose: C-SKY ELF ABI header defining relocation IDs, an attributes section type, and object-attribute tags/values for ISA, DSP, VDSP, and FPU properties. Important symbols include `R_CKCORE_*` relocations covering PC-relative, GOT/PLT, TLS, and callgraph forms; `SHT_CSKY_ATTRIBUTES`; `Tag_CSKY_*`; and value enums like `VAL_CSKY_FPU_ABI_HARD`. Dependencies/integration: builds on `elf/reloc-macros.h` and common `SHT_LOPROC`; this is both relocation numbering and attribute-schema definition for C-SKY objects. Risks/study notes: comment says relocation order must match a BFD reloc table elsewhere, so numeric reordering would silently break backend mapping.
