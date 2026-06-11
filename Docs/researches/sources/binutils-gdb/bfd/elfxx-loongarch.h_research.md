# Research: sources/binutils-gdb/bfd/elfxx-loongarch.h

Source group: `group-000134-dcc119a6ffea`
Grouped report: `Docs/researches/groups/group-000134-dcc119a6ffea_research.md`

## `sources/binutils-gdb/bfd/elfxx-loongarch.h`
- Purpose: header exposing LoongArch ELF relocation lookup and helper routines to the rest of BFD.
- Important symbols: `loongarch_elf_rtype_to_howto`, `loongarch_reloc_type_lookup`, `loongarch_reloc_name_lookup`, `bfd_elf_loongarch_larch_reloc_name_lookup`, `bfd_elf_loongarch_adjust_reloc_bitsfield`, `bfd_elf32_loongarch_set_data_segment_info`, `bfd_elf64_loongarch_set_data_segment_info`, and `loongarch_write_unsigned_leb128`.
- Integration role: defines the public internal API for linker/assembler/backend code to translate relocations, adjust encoded bitfields, configure data-segment info by ELF class, and emit ULEB128 relocation results.
- Dependencies: includes `elf/common.h` and `elf/internal.h`, so this header sits directly on the ELF/BFD internal representation layer rather than being a frontend interface.
- ABI/configuration note: `PLT_LOCAL_IFUNC_P(INFO, H)` encapsulates the visible policy for treating a PLT reference as targeting a local IFUNC, combining `dynindx`, executable/shared visibility, `def_regular`, and `STT_GNU_IFUNC`.
- Risks/study notes: the macro is semantically dense and worth checking whenever IFUNC PLT behavior is under review. The header otherwise mainly serves as the declaration surface for the more substantial relocation machinery in `elfxx-loongarch.c`.
