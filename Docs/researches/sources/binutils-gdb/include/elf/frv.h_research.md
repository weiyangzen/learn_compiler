# Research: sources/binutils-gdb/include/elf/frv.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/frv.h`
Purpose: FRV ELF header with relocation numbers and a dense `e_flags` bitmap describing register-file width, double-word/media/PIC modes, CPU subtype, and related codegen features. Important symbols include GOT/fdesc/TLS relocations, `EF_FRV_GPR_*`, `EF_FRV_FPR_*`, `EF_FRV_PIC_FLAGS`, CPU IDs like `EF_FRV_CPU_FR550`, and `EF_FRV_ALL_FLAGS`. Dependencies/integration: includes `elf/reloc-macros.h`; linkers/readers use flags to reject incompatible objects and relocations to drive GOT/TLS/fdesc processing. Risks/study notes: multiple orthogonal features are packed into one flag word, so mask discipline matters; `ALL_FLAGS` is a useful checklist for validation.
