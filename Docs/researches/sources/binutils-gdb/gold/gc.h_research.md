# Research: sources/binutils-gdb/gold/gc.h

Source group: `group-000433-f77ceb51cc3d`
Grouped report: `Docs/researches/groups/group-000433-f77ceb51cc3d_research.md`

## `sources/binutils-gdb/gold/gc.h`
- Purpose: declarations for section garbage collection and shared relocation-processing template logic used by both `--gc-sections` and ICF.
- Important symbols/configuration: `Garbage_collection`, `Sections_reachable`, `Section_ref`, `Cident_section_map`, `Symbols_data`, `gc_process_relocs`, `get_embedded_addend_size`.
- Dependencies: `elfcpp.h`, `symtab.h`, `object.h`, `icf.h`, global `parameters`, target hooks `gc_add_reference`, scan policy methods on template parameter `Scan`.
- Integration role: `Garbage_collection` stores the section reference graph and section-name aliases for `__start_/__stop_`; `gc_process_relocs` is the core generic walker that interprets relocations, feeds GC edges, and simultaneously records ICF metadata.
- Risks: template logic is dense and multiplexes GC, ICF, function-pointer safety, local/global symbol handling, and C-identifier section retention; this is a high-regression area. `cident_section_name` is reused per relocation iteration and only affects later GC insertion when a matching start/stop symbol is referenced.
- Study notes: local relocations mark section references directly from local symbol section indices; global relocations may resolve through forwarders and only contribute GC edges when the symbol ultimately maps to a non-dynamic ordinary section.
