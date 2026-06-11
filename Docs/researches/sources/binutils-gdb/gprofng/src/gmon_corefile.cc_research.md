# Research: sources/binutils-gdb/gprofng/src/gmon_corefile.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gmon_corefile.cc`
Initializes BFD state for the profiled executable and builds the function symbol table used by gmon import. `core_init` opens the object, finds `.text`/`$CODE$`, canonicalizes normal and synthetic symbols, and derives `insn_boundary`/`offset_to_code` from architecture; `core_sym_class`, `get_src_info`, `source_file_lookup_path`, and `core_create_function_syms` filter symbols, attach source/line metadata, honor optional `function_map` remapping, and finalize `Sym_Table`. Integration is central: later histogram, arc, and BB code depend on `core_bfd`, `core_text_sect`, and `symtab`; risks are strong BFD/.text assumptions, linear source-file lookup, and host-specific filtering logic (`__osf__`, symbol-leading-char heuristics).
