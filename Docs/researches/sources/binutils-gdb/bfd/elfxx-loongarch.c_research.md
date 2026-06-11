# Research: sources/binutils-gdb/bfd/elfxx-loongarch.c

Source group: `group-000134-dcc119a6ffea`
Grouped report: `Docs/researches/groups/group-000134-dcc119a6ffea_research.md`

## `sources/binutils-gdb/bfd/elfxx-loongarch.c`
- Purpose: LoongArch ELF relocation backend. This chunk is dominated by a large relocation HOWTO table plus helper logic for relocation lookup, instruction-field adjustment, in-place add/sub relocations, and ULEB128 relocation writes.
- Important symbols/configuration: `loongarch_reloc_howto_type` extends `reloc_howto_type` with a BFD reloc enum, an optional `adjust_reloc_bits` callback, and a LoongArch assembler-facing relocation name; macros `LOONGARCH_HOWTO`, `LOONGARCH_DEFAULT_HOWTO`, and `LOONGARCH_EMPTY_HOWTO` standardize table entries.
- Relocation table role: `loongarch_howto_table[]` is the ABI map from ELF relocation number to encoding behavior. It covers standard absolute/PC-relative forms, dynamic relocations, TLS variants, stack-operator relocations (`SOP_*`), linker relaxation markers (`RELAX`, `DELETE`, `ALIGN`), CFA/DWARF helpers, medium-model calls (`CALL30`, `CALL36`), and TLS descriptor relocations.
- Lookup and naming: `loongarch_elf_rtype_to_howto`, `loongarch_reloc_name_lookup`, `loongarch_reloc_type_lookup`, and `bfd_elf_loongarch_larch_reloc_name_lookup` provide conversion among ELF relocation number, BFD relocation code, full ELF relocation name, and compact LoongArch relocation mnemonic.
- Bitfield adjustment logic: `reloc_bits`, `reloc_sign_bits`, `reloc_unsign_bits`, and `reloc_bits_sanity` enforce alignment/overflow expectations and repack values into nontrivial instruction layouts. Special cases for `B26`, `B21`, `CALL36`, and `CALL30` show that some relocations spread a value across discontiguous fields and may need sign-aware carry handling.
- Add/sub relocations: `loongarch_elf_add_sub_reloc` updates in-place integer contents for local label arithmetic; `loongarch_elf_add_sub_reloc_uleb128` does the same for variable-length unsigned LEB128 data and writes back via `loongarch_write_unsigned_leb128`.
- Dependencies: uses BFD core services heavily, including `_bfd_error_handler`, `bfd_get`/`bfd_put`, `bfd_reloc_offset_in_range`, `_bfd_safe_read_leb128`, `bfd_octets_per_byte`, and the LoongArch ELF relocation constants from `elf/loongarch.h`.
- Risks: correctness is table-driven and callback-driven, so mismatches between `dst_mask`, `rightshift`, `bitpos`, and `adjust_reloc_bits` would corrupt encodings; `BFD_ASSERT (ARRAY_SIZE (...) == R_LARCH_count)` ties the table rigidly to the external enum; several error comments note that assembler callers may pass `NULL` `abfd`, reducing diagnostic richness.
- Study notes: treat the file as two layers. First, the relocation catalog encodes the LoongArch ABI. Second, the helper functions show which relocations need extra semantic massaging beyond generic BFD relocation application.
