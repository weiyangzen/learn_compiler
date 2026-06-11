# Research: sources/binutils-gdb/bfd/elf32-vax.c

Source group: `group-000120-c25f1910d236`
Grouped report: `Docs/researches/groups/group-000120-c25f1910d236_research.md`

## `sources/binutils-gdb/bfd/elf32-vax.c`
Implements the 32-bit ELF backend for VAX, with strong emphasis on dynamic linking. It defines relocation tables, VAX-specific linker hash extensions, GOT/PLT allocation, dynamic relocation emission, copy reloc support, and final `.plt`/`.got` materialization.

Important symbols and mechanisms:
- `howto_table`, `reloc_map`, `rtype_to_howto`, `reloc_type_lookup`, `reloc_name_lookup` define relocation metadata and BFD mapping.
- `struct elf_vax_link_hash_entry` extends the generic ELF hash entry with `pcrel_relocs_copied` and `got_addend`.
- `elf_vax_check_relocs` decides whether references need GOT, PLT, copied dynamic relocs, or GC metadata for GNU vtable relocs.
- `elf_vax_adjust_dynamic_symbol` chooses between PLT entries, direct resolution, or `.dynbss`/copy-reloc allocation for imported data.
- `elf_vax_early_size_sections` / `elf_vax_late_size_sections` size and optionally discard dynamic sections depending on static vs dynamic/shared link mode.
- `elf_vax_relocate_section` handles final relocation, including indirect GOT/PLT rewrites and emission of runtime relocations into `.rela.*`.
- `elf_vax_finish_dynamic_symbol` and `elf_vax_finish_dynamic_sections` write actual PLT/GOT entries and dynamic tags.

Dependencies and integration role:
- Depends on generic ELF dynamic-link infrastructure (`_bfd_elf_create_got_section`, `_bfd_elf_add_dynamic_tags`, `_bfd_final_link_relocate`, linker-created sections like `.got`, `.plt`, `.rela.*`).
- Uses `elf/vax.h` for relocation and flag constants.
- Serves as the VAX target’s bridge between static reloc semantics and SVR4-style dynamic loader contracts.

Risks and study notes:
- Shared/static/-Bsymbolic paths diverge heavily; correctness depends on refcount bookkeeping (`got.refcount`, `plt.refcount`) and later section sizing passes.
- VAX PC-relative relocations are unusual: the code manually subtracts relocation size because the ISA defines PC-relative offsets from the end of the relocated field.
- GOT addend mismatches only warn, so mixed objects may proceed with potentially surprising semantics.
- Many decisions are name-based (`.plt`, `.rela.plt`, `.dynbss`), which is conventional in BFD but brittle if section conventions change.
