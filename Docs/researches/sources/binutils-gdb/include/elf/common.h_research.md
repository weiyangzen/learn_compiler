# Research: sources/binutils-gdb/include/elf/common.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/common.h`
Purpose: master cross-target ELF constant catalog for identification bytes, file/section/program types, machine IDs, note types, symbol/relocation packing macros, dynamic tags, GNU properties, versioning, syminfo, group flags, and auxv tags. Important symbols span `EI_*`, `EM_*`, `PT_*`, `SHT_*`, `SHF_*`, `NT_*`, `ELF_ST_*`, `ELF32_R_*`/`ELF64_R_*`, `DT_*`, `DF_*`, `VER_*`, `GNU_PROPERTY_*`, and `AT_*`. Dependencies/integration: architecture headers layer on top of these macros; this is effectively the shared ABI vocabulary for both external and internal ELF representations. Risks/study notes: many values intentionally alias or preserve legacy conflicts, OS/proc ranges overlap historical uses, and the file mixes standardized ELF with GNU/Solaris/Linux/OpenBSD/FreeBSD/OpenVMS extensions, so consumers must not assume one specification source.
