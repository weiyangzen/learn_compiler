## `sources/binutils-gdb/gas/config/tc-aarch64.c` (chunk `924a16b1ebbc-00001-of-00002`)

Purpose: this chunk is the core front half of the GAS AArch64 backend. It defines target state, register/operand parsing, target pseudo-ops, literal-pool handling, relocation parsing/selection, operand diagnostics, and the main `md_assemble` flow that turns one assembly line into encoded AArch64 instruction bytes plus fixups.

Important symbols and configuration:
- Target/ABI state:
  - `cpu_variant`, `mcpu_cpu_opt`, `march_cpu_opt`, `cpu_default` drive ISA feature selection.
  - `enum aarch64_abi_type`, `aarch64_abi`, `ilp32_p`, `llp64_p` control ABI-specific behavior.
  - ELF-only globals such as `GOT_symbol`, `default_arch`, SFrame/CFI registers, and mapping-symbol support are compiled conditionally.
- Per-instruction state:
  - `struct reloc`, `struct aarch64_instruction`, global `inst`, and `insn_sequence` accumulate parse results, pending fixups, and literal-pool requests.
  - `reset_aarch64_instruction`, `aarch64_set_gas_internal_fixup`, `assign_imm_if_const_or_fixup_later` are central for deferred encoding/fixup behavior.
- Register/type system:
  - `AARCH64_REG_TYPES` macro expands into `aarch64_reg_type`, bitmasks, and `reg_type_masks`.
  - `reg_entry`, `reg_names[]`, `parse_reg`, `parse_typed_reg`, `parse_vector_reg_list`, `parse_reg_with_qual` implement rich parsing for GPR, FP/SIMD, SVE, SME, ZA, PN, and ZT0 forms.
  - `vector_type_el`, `vectype_to_qualifier`, and suffix/index parsing encode `.b/.h/.s/.d/.q`, predication `/z` `/m`, and element indexing.
- Relocations:
  - `reloc_table[]` maps textual modifiers like `:lo12:`, `:pg_hi21:`, `:tlsdesc:` to BFD relocation kinds.
  - `find_reloc_table_entry`, `aarch64_force_reloc`, `process_movw_reloc_info`, `ldst_lo12_determine_real_reloc_type` normalize pseudo-relocs into exact backend/linker fixups.
- Directives/pseudo-ops:
  - `md_pseudo_table[]` wires `.req`, `.unreq`, `.ltorg`, `.pool`, `.cpu`, `.arch`, `.inst`, `.tlsdesc*`, `.variant_pcs`, `.word/.xword`, PE-specific `.secrel32/.secidx`, etc.
  - Literal pools are managed by `literal_pool`, `find_or_make_literal_pool`, `add_to_lit_pool`, `s_ltorg`.
- Diagnostics:
  - Low-cost parse-time error capture uses `inst.parsing_error` plus helpers like `set_expected_reg_error`, `set_fatal_syntax_error`, `first_error_fmt`.
  - Multi-template error reporting is aggregated in `operand_error_report`; `better_error_p` and `output_operand_error_report` try to choose the most useful final message.
- Main assembly path:
  - `md_assemble` does mnemonic lookup, template iteration, operand parsing, “programmer-friendly” fixups, libopcodes encoding, CPU feature validation, fixup emission, and dwarf/ginsn hooks.
  - `parse_operands` is the dominant dispatcher over `AARCH64_OPND_*` kinds and covers normal A64, SVE, SME, system-register, relocation, and special addressing syntaxes.

Dependencies and integration role:
- This file sits between GAS generic machinery and AArch64 libopcodes/BFD definitions.
- It depends heavily on GAS internals (`expression`, `frag_*`, symbols, sections, pseudo-op dispatch, diagnostics), BFD relocation enums, and libopcodes AArch64 metadata/helpers such as `aarch64_opcode_encode`, operand qualifier logic, system-register tables, and feature checks.
- ELF integration is substantial: mapping symbols (`$x`, `$d`), TLS/TLSDESC directives, `.variant_pcs`, DWARF CFI, SFrame/SCFI, and synthesized ginsns.
- PE/COFF paths are also present for section-relative emission.

Risks and tricky areas:
- The parser is extremely stateful: global `inst`, `input_line_pointer`, `last_label_seen`, per-segment `mapstate`, and literal-pool globals make behavior order-sensitive.
- Error handling is intentionally cheap and merged across opcode templates; changing parser helpers can easily degrade diagnostic quality.
- Addressing and relocation parsing have many coupled special cases; `BFD_RELOC_AARCH64_GAS_INTERNAL_FIXUP` and pseudo-reloc rewriting are easy places for silent regressions.
- Register parsing for SVE/SME/ZA mixes suffixes, indexes, register lists, and optional operands; edge cases are guarded by many hand-coded checks rather than a single grammar.
- Literal-pool behavior depends on section/subsection and manual `.ltorg`; overflow or wrong pool placement can surface late.
- Several “programmer-friendly” rewrites intentionally diverge from preferred architectural syntax, so parse success does not imply the original textual form was canonical.

Study notes:
- Best reading path in this chunk:
  1. Data model: `aarch64_instruction`, `reg_entry`, `vector_type_el`, `reloc_table_entry`.
  2. Primitive parsers: expressions, registers, vector types, shifts, addresses.
  3. `parse_operands` switch over `AARCH64_OPND_*`.
  4. `programmer_friendly_fixup`, `do_encode`, `output_inst`, `md_assemble`.
  5. Directive/literal-pool/mapping-symbol helpers.
- The chunk already shows the file’s architecture clearly: parse into a rich IR, optionally rewrite it, let libopcodes validate/encode, then emit fixups and target-specific metadata.
- This is only a partial view of the source file; later hooks such as relaxation/fixup application are not visible here, so relocation and encoding behavior should be interpreted as front-end preparation only.
