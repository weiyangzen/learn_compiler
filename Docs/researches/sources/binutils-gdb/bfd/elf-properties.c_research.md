# Research: sources/binutils-gdb/bfd/elf-properties.c

Source group: `group-000099-759c221aec65`
Grouped report: `Docs/researches/groups/group-000099-759c221aec65_research.md`

## `sources/binutils-gdb/bfd/elf-properties.c`
- Purpose: generic GNU `.note.gnu.property` parsing, property list management, merge logic across inputs, note rewriting, and class-size conversion for output ELF files.
- Important symbols/config: property lists are kept sorted; `_bfd_elf_find_property`, `_bfd_elf_get_property`, and internal insert/remove helpers manage them; `_bfd_elf_parse_gnu_properties` parses note payloads; `elf_merge_gnu_properties` encodes merge semantics for stack size, no-copy-on-protected, memory sealing, and generic `UINT32_{OR,AND}` ranges; `_bfd_elf_link_setup_gnu_properties` is the main linker-time orchestrator.
- Dependencies/integration: depends on backend callbacks `parse_gnu_properties`, `merge_gnu_properties`, and `fixup_gnu_properties` for processor-specific handling; updates linker flags such as `extern_protected_data`, `nocopyreloc`, `indirect_extern_access`, and cached property booleans on the `bfd`.
- Risks: parse failures clear the entire property list rather than partially recovering; `_bfd_elf_get_property` aborts the process via `_exit` on OOM; `elf_find_and_remove_property` explicitly leaks removed nodes; merge behavior is nontrivial because missing `AND` properties force removal while missing `OR` properties may preserve or add entries.
- Study notes: the canonical output is always regenerated and re-sorted, even if inputs were unsorted; alignment differs by ELF class (4 vs 8); `GNU_PROPERTY_1_NEEDED_INDIRECT_EXTERN_ACCESS` has side effects beyond the property itself, including implied `NO_COPY_ON_PROTECTED`.
