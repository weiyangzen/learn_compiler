# Research: sources/binutils-gdb/gas/read.c

Source group: `group-000211-0b5a76daeb49`
Grouped report: `Docs/researches/groups/group-000211-0b5a76daeb49_research.md`

## `sources/binutils-gdb/gas/read.c`
- Purpose: main GAS front-end parser and pseudo-op engine. It initializes syntax state, reads scrubbed source buffers, handles labels/pseudo-ops/instructions/macros/includes, emits fragments/fixups, and coordinates debug/listing side effects.
- Important global/parser state: `input_line_pointer`, `lex_type[256]`, include-dir tables, `abs_section_offset`, `line_label`, `mri_common_symbol`, MRI alignment state, current `.func` names, optional bundle-lock state, deferred diagnostics, and pseudo-op hash `po_hash`.
- Core integration points:
  - `read_begin`/`read_end` initialize parser tables, stabs, MRI/bundle state, and cleanup.
  - `read_a_source_file` is the main loop: it drives input scrubbing, listing emission, macro expansion (`try_macro`), pseudo-op dispatch from `potable`, label handling, instruction assembly via `md_assemble`, and end-of-file cleanup.
  - `pobegin` merges target/object/portable/CFI pseudo-op tables with override rules.
- Major feature clusters:
  - Source parsing helpers: string/name readers, end-of-line scanners, temporary ILP swapping, whitespace/end-of-line handling.
  - Pseudo-ops: alignment, sections, symbols (`.comm`, `.lcomm`, `.set`, `.weakref`), data emitters (`cons`, `float_cons`, `stringer`, `.base64`, `.incbin`, LEB128), control flow (`.if*`, `.rept`, `.macro`, `.irp`), debug/source mapping (`.file`, `.linefile`, `.func`), bundle constraints, and reloc injection (`.reloc`).
  - Emission helpers: `emit_expr*`, `emit_leb128_expr`, `do_align`, `bss_alloc`, `do_org`, fixup creation, and absolute/BSS safety checks.
- Dependencies: nearly every assembler subsystem appears here: macros, listing, symbols, expr parsing, fragments/subsections, stabs/ECOFF/CodeView/DWARF hooks, input scrubbing, BFD section flags, target hooks (`md_*`, `tc_*`, `obj_*`), conditional assembly, and SCFI/ginsn support.
- Risks/study notes: this is highly stateful and dialect-sensitive. Many code paths depend on compile-time target macros and runtime flags (`flag_mri`, `NO_PSEUDO_DOT`, `flag_synth_cfi`, `HANDLE_BUNDLE`). The parser mutates the input buffer in place, so correctness often depends on restoring terminators/line pointers precisely. For study, trace `read_a_source_file`, `s_macro`/`try_macro`, `cons_worker`/`emit_expr_with_reloc`, and `s_space` as representative control/data emission paths.
