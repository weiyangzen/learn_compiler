# Research: sources/binutils-gdb/ld/ldelfgen.c

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldelfgen.c`
- Purpose: shared ELF-target logic for segment mapping, SHF_LINK_ORDER fixups, and optional CTF integration.
- Important symbols: `struct os_sections` caches input-section ordering metadata on each output section; `link_order_scan`, `compare_link_order`, `fixup_link_order` reorder input section statements to match linked-to section layout; `ldelf_map_segments` drives relax/layout/segment-map iteration; CTF hooks `ldelf_emit_ctf_early`, `ldelf_acquire_strings_for_ctf`, `ldelf_new_dynsym_for_ctf`.
- Dependencies: uses linker statement trees (`statement_list`, `constructor_list`, `lang_*` section statements), ELF section relations (`elf_linked_to_section`, `elf_program_header_size`, `bfd_elf_map_sections_to_segments`), and optional libctf APIs when `ENABLE_LIBCTF` is enabled.
- Integration role: sits between generic section layout and ELF backend segment mapping, ensuring ordered sections reflect the order of their linked targets before final program-header construction.
- Risks: `ldelf_map_segments` may loop up to 10 times trying to stabilize layout; SHF_LINK_ORDER with mixed ordered/unordered inputs is fatal for relocatable links; fixup works by rewriting existing `lang_input_section_type.section` pointers in place, which is efficient but brittle if other code caches earlier ordering assumptions.
- Study notes: CTF support has early-vs-late emission paths; when not targeting ELF, `ldelf_emit_ctf_early` returns true so CTF can be emitted before ELF-specific strtab/dynsym timing exists.
