# Research: sources/binutils-gdb/include/elf/hppa.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/hppa.h`
Purpose: large HPPA ELF ABI header defining PA-RISC flags, section/program/symbol extensions, a very detailed relocation enum, HP-specific dynamic tags, and note/binding metadata. Important symbols include `EF_PARISC_*`, `SHT_PARISC_*`, `SHF_PARISC_*`, `STT_PARISC_MILLI`, the extensive `R_PARISC_*` set with inline formula comments, TLS aliases/macros, HP dynamic tags `DT_HP_*`, and HP program-header/note constants. Dependencies/integration: depends on common ELF ranges plus `elf/reloc-macros.h`; this header is both ABI constant table and relocation semantics reference. Risks/study notes: it mixes standardized PA-ELF, HP-UX compatibility, and GNU aliases; the relocation comments are critical because names alone do not convey LR/RR/LTOff semantics.
