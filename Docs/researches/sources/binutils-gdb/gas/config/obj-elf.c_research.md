# Research: sources/binutils-gdb/gas/config/obj-elf.c

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-elf.c`
- Purpose: main ELF object-format implementation for GAS, including pseudo-op registration, section switching/creation, symbol attributes (`.type`, `.size`, visibility, `.symver`), common/tls-common handling, group sections, optional ECOFF debug interop, and final file fixups.
- Important symbols/configuration: `elf_pseudo_table` and `ecoff_debug_pseudo_table`; section/group state via `previous_section`, `section_stack`, `groups`; core section logic in `change_section`, `obj_elf_section`, `obj_elf_parse_section_letters`; symbol handlers `elf_file_symbol`, `elf_common_parse`, `obj_elf_local/weak/visibility/symver/type/size/ident`; group support `elf_set_group_name`, `elf_adjust_symtab`; file hooks `elf_frob_symbol`, `elf_frob_file_before_adjust`, `elf_frob_file_after_relocs`, `elf_begin`, `elf_end`; `elf_format_ops`.
- Dependencies: broad dependence on GAS core, BFD ELF backend APIs, optional ECOFF debug helpers, DWARF2, ginsn/SCFI support, and target-specific ELF headers/macros.
- Integration role: this is the dominant ELF backend glue, translating assembler directives into ELF section headers, symbol table attributes, versioned aliases, COMDAT/group metadata, debug notes, and post-reloc fixups.
- Risks/study notes: section parsing is highly stateful and supports many dialects; special-section heuristics and compatibility exceptions are encoded inline. `.symver` handling can rename, clone, hide, localize, or remove symbols late in processing, which is easy to misread. Group sections are built in multiple phases: membership tracked during assembly, synthetic `.group` sections emitted later. Object-attribute initialization/cleanup is also tied into `elf_begin`/`elf_end`.
