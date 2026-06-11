# Research: sources/binutils-gdb/bfd/elf32-crx.c

Source group: `group-000103-558f41792f09`
Grouped report: `Docs/researches/groups/group-000103-558f41792f09_research.md`

## `sources/binutils-gdb/bfd/elf32-crx.c`

Purpose: BFD ELF backend for CRX, primarily implementing CRX relocation descriptions, final relocation application, and linker relaxation for shrinking branches and immediates.

Important symbols/configuration:
- `crx_reloc_map` and `crx_elf_howto_table` define the CRX relocation surface: PC-relative branch forms (`REL4/8/16/24/32`), register-relative forms, absolute/immediate/data-number forms, and switch-table relocs (`SWITCH8/16/32`).
- `elf_crx_reloc_type_lookup`, `elf_crx_reloc_name_lookup`, and `elf_crx_info_to_howto` connect BFD and ELF relocation encodings to `howto` entries.
- `crx_elf_final_link_relocate` is the core reloc writer. It handles CRX quirks:
  - instruction reloc fields often start two bytes after the relocation site;
  - `REL4` gets special branch adjustment;
  - switch relocs use addend-only semantics;
  - instruction encoding is mixed-endian across 16-bit words, while data relocations like `NUM32`/`SWITCH32` use normal little-endian `bfd_put_32`.
- Relaxation support centers on `elf32_crx_relax_section` and `elf32_crx_relax_delete_bytes`, shrinking:
  - `REL32 -> REL16`
  - `REL16 -> REL8`
  - `REL24 -> REL8_CMP`
  - `IMM32 -> IMM16`

Dependencies and integration role:
- Depends on generic ELF/BFD relocation helpers, local/global symbol resolution (`RELOC_FOR_GLOBAL_SYMBOL`), section/symbol table readers, and `elf32-target.h`.
- Supplies backend hooks for relocation, relaxation, and “relocated section contents” generation: `elf_backend_relocate_section`, `bfd_elf32_bfd_relax_section`, and `bfd_elf32_bfd_get_relocated_section_contents`.
- `elf32_crx_get_relocated_section_contents` exists because relaxing may mutate cached section contents/relocs/symbols, so generic relocated-content logic is insufficient.

Risks:
- Relaxation mutates section bytes, reloc offsets, local symbol values, and global symbol definitions in place; consistency depends on `elf32_crx_relax_delete_bytes` updating every affected structure correctly.
- Switch-table reloc addends are adjusted manually when symbols move; this is easy to miss or regress.
- `elf_crx_reloc_type_lookup` prints unsupported relocation diagnostics with `printf`, which is unusual in BFD code and weaker than structured error reporting.
- Overflow logic in `crx_elf_final_link_relocate` is hand-rolled and tied to `howto` bit sizes/right shifts; edge cases around signedness or mixed-endian instruction fields merit careful testing.

Study notes:
- The file is much simpler than the CRIS backend: no PLT/GOT/TLS/shared-library policy, mostly relocation encoding plus relaxation.
- The most important architectural detail is CRX instruction storage: immediate fields in instructions are not written like plain little-endian 32-bit data.
- For understanding relaxation, trace one transform end-to-end: fit test, opcode rewrite, reloc type rewrite, byte deletion, then symbol/reloc offset repair.
