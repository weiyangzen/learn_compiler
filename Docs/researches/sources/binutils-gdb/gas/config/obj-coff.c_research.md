# Research: sources/binutils-gdb/gas/config/obj-coff.c

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-coff.c`
- Purpose: main COFF object-format implementation for GAS, including section handling, `.def/.endef` debug symbols, line numbers, weak/common handling, PE extensions, and embedded SEH support.
- Important symbols/configuration: included SEH sources; stack helper type/functions; tag table helpers; directive handlers like `obj_coff_bss`, `obj_coff_def/endef/dim/line/size/scl/tag/type/val/section/ident/ln/loc/weak`; symbol hooks `coff_obj_symbol_new_hook`, `coff_obj_symbol_clone_hook`, `coff_frob_symbol`; section finalization `coff_frob_section`, `coff_adjust_section_syms`, `obj_coff_finalize_section_relocs`; `coff_format_ops`.
- Dependencies: deep dependence on BFD COFF internals (`combined_entry_type`, aux entry layout), GAS symbol-chain machinery, fragment/reloc handling, and platform feature macros like `TE_PE`, `OBJ_XCOFF`.
- Integration role: this is the central COFF backend, mapping generic GAS parsing and symbol models to COFF-native symbol tables, aux entries, section headers, reloc counts, and debug records.
- Risks/study notes: this file is stateful and dense. Debug symbol merging via `.def/.endef` is subtle, especially around functions, tags, forwarded `.val`, and symbol order constraints. `obj_coff_section` implements permissive flag parsing but warns on changed attributes later; section identity and auxiliary metadata are easy to break. PE weak-symbol handling uses synthetic alternate symbols with naming conventions, so symbol lifecycle bugs here can affect linker-visible behavior.
