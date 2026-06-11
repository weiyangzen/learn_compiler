# Research: sources/binutils-gdb/gas/config/tc-alpha.c

Source group: `group-000175-0f4c55970192`
Grouped report: `Docs/researches/groups/group-000175-0f4c55970192_research.md`

## `sources/binutils-gdb/gas/config/tc-alpha.c`
Purpose: main Alpha GAS backend implementation. It handles instruction parsing, macro expansion, fixup/relocation generation, target directives, literal-pool management, object-format differences, unwind/debug metadata, and final relocation/object emission.

Important symbols/configuration:
- Core data structures:
  - `struct alpha_fixup` stores an expression plus relocation code, with EVAX-only linkage metadata.
  - `struct alpha_insn` packages a 32-bit instruction plus up to two fixups and a relocation sequence id.
  - `struct alpha_reloc_tag` is the central bookkeeping structure for `!literal`, `!lituse_*`, `!gpdisp`, TLS, and EVAX linkage pairing.
  - `struct alpha_macro` describes synthetic instructions/macros and accepted argument shapes.
- Parsing pipeline:
  - `tokenize_arguments` tokenizes registers, parenthesized registers, expressions, and ELF explicit reloc syntax `!reloc!seq`.
  - `find_opcode_match` / `find_macro_match` resolve overloaded opcodes/macros against operand patterns and CPU feature masks.
  - `assemble_tokens`, `assemble_insn`, `emit_insn` form the main assembly pipeline.
- Literal and relocation machinery:
  - `load_expression` is the key helper for materializing symbol addresses and large constants, using `.lita`, `.lit8`, ELF literal relocs, or EVAX linkage pools.
  - `alpha_adjust_relocs` / `alpha_before_fix` reorder literal-related relocations so masters and slaves are adjacent before writing output.
  - `emit_insn` maps internal fixups into GAS `fixS`, attaches sequence info, and builds `BFD_RELOC_ALPHA_*` state.
  - `md_apply_fix`, `alpha_force_relocation`, `alpha_fix_adjustable`, and `tc_gen_reloc` define how Alpha fixups are resolved or preserved into object files.
- Macro expansion layer:
  - Load/store helpers like `emit_ir_load`, `emit_loadstore`, `emit_ldXu`, `emit_stX`, `emit_uldXu`, `emit_ustX`.
  - Control-flow helpers like `emit_jsrjmp`, `emit_retjcr`, `emit_ldgp`.
  - Software-emulated arithmetic macros like `emit_division`.
- Target directives and options:
  - `md_pseudo_table` wires many Alpha-, ECOFF-, ELF-, and EVAX-specific pseudo-ops.
  - `.ent/.end/.frame/.mask/.fmask/.prologue` support frame metadata.
  - `md_parse_option` handles `-m*`, `-G`, `-32addr`, `-relax`, ELF `-mdebug`, EVAX `-replace`, etc.
- Backend entry points:
  - `md_begin`, `md_assemble`, `md_section_align`, `md_atof`, `md_pcrel_from`, `md_undefined_symbol`.

Dependencies and integration role:
- Includes generic assembler infrastructure (`as.h`, `subsegs.h`, `dwarf2dbg.h`, `dw2gencfi.h`) plus Alpha ISA metadata from `opcode/alpha.h`.
- Uses BFD relocation APIs heavily: relocation lookup, howto widths, emitted `arelent`s, section flags/alignment, GP-size configuration.
- Has substantial object-format branching:
  - ECOFF: GP value selection, `.lita`, ECOFF debugging directives.
  - ELF: explicit relocation operands, synthetic `.eh_frame` generation, section flag letters, TLS relocations.
  - EVAX/OpenVMS: link pool, procedure descriptors, VMS section flags, call-optimization relocs like `BFD_RELOC_ALPHA_NOP/BOH/LDA`.
- Integrates with generic GAS label/alignment handling via `alpha_define_label`, `alpha_align`, `alpha_cons_align`, and `alpha_handle_align`.

Risks:
- Very high preprocessor complexity; behavior differs sharply between `OBJ_ECOFF`, `OBJ_ELF`, and `OBJ_EVAX`, so any change must be validated per format.
- Relocation sequencing is fragile: `!literal`, `!lituse_*`, `!gpdisp`, TLSGD/TLSLDM, and multi-section cases depend on `alpha_reloc_tag` invariants.
- Many macros require scratch registers like `$at`, `$t9-$t12`, or assume GP/PV conventions; `.set noat` and alternate ABI expectations can break expansions.
- Alignment mutates pending label placement; pseudo-ops like `.quad`, float constants, and code alignment can move symbol values after label definition.
- EVAX paths embed linker-specific semantics directly into relocation selection and instruction rewriting, which is difficult to reason about without VMS/BFD context.
- No tests are visible here; correctness depends on backend conventions and linker expectations rather than local assertions alone.

Study notes:
- For control flow, follow `md_assemble -> tokenize_arguments -> assemble_tokens -> assemble_insn/emit_* -> emit_insn -> md_apply_fix/tc_gen_reloc`.
- For explicit relocation syntax, study `alpha_reloc_op`, `get_alpha_reloc_tag`, `alpha_adjust_relocs`, and the `emit_insn` cases that populate `tc_fix_data`.
- For ABI/unwind behavior, focus on ELF `.ent/.frame/.mask/.prologue` handlers and `alpha_elf_md_finish`.
- For data/code layout, inspect `alpha_align`, `alpha_handle_align`, `s_alpha_float_cons`, and literal-pool creation.
