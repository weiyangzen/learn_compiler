# Research: sources/bpf-next/tools/objtool/check.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/check.c`
- Purpose: Core objtool analysis engine: decode sections, classify symbols, build CFGs and alternative flows, track CFI/stack state, validate noinstr/uaccess/retpoline/IBT/SLS rules, and emit generated metadata sections.
- Important symbols: `decode_sections()`, `validate_branch()`, `update_cfi_state()`, `add_jump_destinations()`, `add_call_destinations()`, `add_special_section_alts()`, `add_jump_table_alts()`, `read_unwind_hints()`, `create_*_sections()`, `check()`.
- Dependencies: Nearly every objtool subsystem plus arch hooks from `objtool/arch.h`, ELF helpers, checksum/disassembly/trace/special parsing, Linux hash/list helpers, and architecture-specific CFI initialization.
- Integration role: Central coordinator. Arch backends only classify instructions and register conventions; this file turns that into whole-function validation and metadata rewriting.
- Risks: Highly heuristic. Correctness depends on arch decoders emitting precise stack ops and symbol/relocation resolution being accurate. Many validations reuse shared mutable fields on `instruction`, so ordering in `decode_sections()` is critical and explicitly documented in comments.
- Study notes: Key abstractions are `instruction`, `stack_op`, `cfi_state`, and `alternative`. `update_cfi_state()` is the most important study path for understanding stack validation semantics, especially DRAP, stack swizzles, and frame-pointer recognition.
