## `sources/binutils-gdb/gas/config/tc-cr16.c`
Purpose: CR16 GAS backend implementation for parsing mnemonics/operands, selecting opcode templates from `opcode/cr16.h`, encoding instructions, creating fixups/relocations, and handling assembler/linker relaxation for variable-length branches.

Important symbols/configuration:
- Global target hooks and syntax tables: `comment_chars`, `line_separator_chars`, `md_pseudo_table`, `md_relax_table`.
- Core state: `cr16_inst_hash`, register hash tables, global `instruction`, `output_opcode`, `relocatable`, `ins_parse`, `cur_arg_num`.
- Pseudo-op support: `l_cons` adds CR16-specific `.long`/`.4byte` handling, including unusual `@c` code-label tagging affecting `BFD_RELOC_CR16_NUM32a`.
- Relocation/fixup path: `cr16_cons_fix_new`, `tc_gen_reloc`, `md_apply_fix`, `cr16_force_relocation`, `md_pcrel_from`.
- Relaxation path: `md_estimate_size_before_relax`, `md_convert_frag`, `md_relax_table`.
- Parsing/assembly pipeline: `md_assemble` -> `cr16_assemble` -> `parse_insn`/`parse_operands` -> `assemble_insn` -> `print_insn`.

Dependencies:
- GAS core APIs from `as.h`, frag/fixup helpers, expression parser, DWARF hooks.
- Opcode/register/operand metadata from `opcode/cr16.h`.
- ELF relocation numbers from `elf/cr16.h`.
- BFD relocation lookup and object emission.

Integration role:
- Implements the full CR16 target-specific `md_*` hook set used by GAS.
- Converts symbolic operands into CR16 relocation types such as `BFD_RELOC_CR16_DISP*`, `IMM*`, `ABS*`, `REGREL*`, GOT/GOTC variants.
- Uses relaxation for branch growth from 8 -> 16 -> 24-bit displacements while keeping linker-visible fixups.

Risks:
- Heavy reliance on global mutable state (`instruction`, `cur_arg_num`, `output_opcode`, `code_label`) makes control flow fragile.
- Operand parsing mutates strings in place and walks delimiters manually; malformed input paths are easy bug sources.
- `get_index_register_pair` uses `||` in a predicate that looks suspiciously always-true for most values, so index-pair validation deserves scrutiny.
- `parse_operands` has an unused `allocated` path except for register-list style code not present here.
- `md_apply_fix` writes resolved values then resets `fx_done` to 0 for debug/linkrelax behavior; this is non-obvious and easy to misread.
- Several instruction-specific rewrites (`bal`, `lsh*` -> `ashu*`, `adjust_if_needed`) encode policy in ad hoc branches.

Study notes:
- Read this together with `opcode/cr16.h` to understand `operand_type`, `argtype`, `instruction->flags`, and opcode table ordering assumptions.
- The key design is table-driven matching plus late relocation selection in `process_label_constant`.
- `print_constant`/`print_operand` contain the ABI-relevant bit layout rules.

## `sources/binutils-gdb/gas/config/tc-cr16.h`
Purpose: CR16 target configuration header wiring the backend into generic GAS/BFD infrastructure.

Important symbols/configuration:
- Target identity: `TARGET_FORMAT "elf32-cr16"`, `TARGET_ARCH bfd_arch_cr16`, little-endian via `TARGET_BYTES_BIG_ENDIAN 0`.
- Relocation/relaxation hooks: `TC_GENERIC_RELAX_TABLE`, `TC_FORCE_RELOCATION`, `TC_LINKRELAX_FIXUP`, `TC_CONS_FIX_NEW`.
- Codegen conventions: `WORKING_DOT_WORD`, `LOCAL_LABEL_PREFIX '.'`, `DWARF2_LINE_MIN_INSN_LENGTH 2`.
- Alignment/integrity: `md_frag_check` enforces 2-byte instruction alignment.
- GOT naming: `GLOBAL_OFFSET_TABLE_NAME "_GLOBAL_OFFSET_TABLE_"`.

Dependencies:
- Expects `cr16_force_relocation` and `cr16_cons_fix_new` from `tc-cr16.c`.
- Ties into generic GAS macros for fixup adjustment and frag validation.

Integration role:
- Declares that CR16 uses assembler/linker relaxation and wants relocations preserved instead of adjusted away.
- Overrides `.cons` relocation creation so CR16-specific numeric relocations are emitted.

Risks:
- `tc_fix_adjustable(fixP) 0` is intentionally conservative; changing it would affect linker-relax correctness.
- `TC_LINKRELAX_FIXUP` only fixes alloc+code sections, so debug/non-code behavior depends on `md_apply_fix` in the C file.

Study notes:
- This file is small but defines the contract the generic assembler uses to invoke CR16 behavior.
- Good starting point for understanding why CR16 code sections are treated specially during relaxation.

## `sources/binutils-gdb/gas/config/tc-cris.c`
Purpose: Full CRIS GAS backend covering instruction parsing, CRIS-specific syntax modes, PIC/TLS relocation suffixes, architecture-version gating, branch/prefix relaxation, and object-format differences between ELF and a.out.

Important symbols/configuration:
- Syntax toggles: `demand_register_prefix`, `symbols_have_leading_underscore`, `.syntax` handlers, `REGISTER_PREFIX_CHAR '$'`.
- Arch model: `enum cris_archs`, `cris_arch`, `cris_arch_from_string`, `cris_insn_ver_valid_for_arch`, `.arch`.
- PIC/TLS support: `pic`, `tls`, `cris_get_reloc_suffix`, `cris_get_specified_reloc_size`.
- Relaxation encoding: `STATE_*` constants, `ENCODE_RELAX`, `md_cris_relax_table`, `cris_relax_frag`, `md_estimate_size_before_relax`, `md_convert_frag`.
- Instruction assembly state: `struct cris_prefix`, `struct cris_instruction`, `cris_process_instruction`, `md_assemble`.
- Auxiliary codegen: `gen_bdap`, `gen_cond_branch_32`, `md_create_short_jump`, `md_create_long_jump`, `cris_number_to_imm`.

Dependencies:
- GAS core parsing/fixup/frag machinery.
- CRIS opcode/register metadata from `opcode/cris.h`.
- DWARF helpers for `.file`, `.loc`, and instruction address tagging.
- BFD object flavor and relocation APIs; behavior differs materially between ELF and a.out.

Integration role:
- Implements a more complex backend than CR16/CRX because CRIS syntax includes prefixes (`BDAP`, `BIAP`, `DIP`, `PUSH`), operand side effects, and architecture-specific opcode legality.
- Emits relaxed branch/prefix sequences, including multi-instruction expansions for long conditional branches and `LAPC`.
- Encodes PIC/TLS suffixes directly in assembly syntax (`:GOT`, `:PLT`, `:GD`, `:TPOFF`, etc.).

Risks:
- The parser is highly stateful and table-format driven; correctness depends on exact `cris_opcodes[].args` conventions.
- Relaxation logic is intricate and split between generic GAS and custom `cris_relax_frag`; subtle segment/symbol cases can miscompile.
- Object-format branching is pervasive (`a.out` vs ELF), especially in reloc emission and symbol handling.
- `cris_process_instruction` multiplexes opcode matching, operand parsing, immediate sizing, prefix construction, and relocation assignment in one large function.
- Many invariants are enforced with `BAD_CASE`/`as_fatal`; malformed tables or new reloc types can fail hard.

Study notes:
- Read in layers: target options and architecture gating first, then prefix parsing (`get_autoinc_prefix_or_indir_op`, `get_3op_or_dip_prefix_op`), then relaxation.
- The most ABI-relevant logic is in relocation suffix parsing, `cris_number_to_imm`, and branch/prefix expansion routines.
- The opcode table schema in `opcode/cris.h` is essential to make sense of argument letters in `cris_process_instruction`.

## `sources/binutils-gdb/gas/config/tc-cris.h`
Purpose: CRIS target header defining GAS integration macros, output-format selection, relocation policy, relaxation routing, and symbol/output quirks.

Important symbols/configuration:
- Dynamic format/machine selection: `TARGET_FORMAT cris_target_format()`, `TARGET_MACH cris_mach()`, `TARGET_ARCH bfd_arch_cris`.
- Little-endian encoding: `md_number_to_chars number_to_chars_littleendian`.
- Relaxation integration: `TC_GENERIC_RELAX_TABLE md_cris_relax_table`, custom `md_relax_frag` dispatch to `cris_relax_frag` for non-same-segment cases.
- Relocation policy: `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_LOCAL`, `tc_fix_adjustable`, `MD_APPLY_SYM_VALUE 0`.
- Symbol/output shaping: `tc_frob_symbol` suppresses ELF `*ABS*` and unresolved noise, `LOCAL_LABELS_DOLLAR 1`.
- Broken `.word` validation: `TC_CHECK_ADJUSTED_BROKEN_DOT_WORD`.

Dependencies:
- Expects helper functions from `tc-cris.c`: `cris_target_format`, `cris_mach`, `cris_relax_frag`, `md_cris_force_relocation`, `tc_cris_check_adjusted_broken_word`.

Integration role:
- Encodes CRIS-specific answers to generic GAS questions: when to relax, when to force relocations, when section-symbol reduction is forbidden, and how to choose target flavor/machine.
- Protects CRIS PIC relocations from over-resolution.

Risks:
- The comments note some macros are workaround-like rather than principled, especially `MD_APPLY_SYM_VALUE`.
- `tc_fix_adjustable` allows `BFD_RELOC_CRIS_32_GOTREL` adjustment while blocking other PIC relocs; this distinction matters for linker semantics.

Study notes:
- This header is important for understanding why CRIS needs custom relax handling beyond same-segment PC-relative defaults.
- It also documents several object-file cleanliness decisions not obvious from the C implementation alone.

## `sources/binutils-gdb/gas/config/tc-crx.c`
Purpose: CRX GAS backend for instruction parsing, operand classification, encoding, reloc generation, and branch relaxation for CRX ELF objects.

Important symbols/configuration:
- Backend state mirrors CR16 structure: `crx_inst_hash`, register/coprocessor hash tables, `instruction`, `output_opcode`, `relocatable`, `ins_parse`.
- Relaxation table `md_relax_table` covers `bCC`, `bal`, and `cmpbr`/`bcop` growth.
- Parsing pipeline: `md_assemble` -> `parse_insn`/`parse_operands` -> `assemble_insn` -> `print_insn`.
- Operand processing: `process_label_constant`, `set_operand`, `parse_operand`, `preprocess_reglist`.
- Relocation/fixup hooks: `crx_force_relocation`, `tc_gen_reloc`, `md_estimate_size_before_relax`, `md_convert_frag`, `md_apply_fix`.
- Instruction-specific adjustments: `handle_LoadStor`, `get_cinv_parameters`, `adjust_if_needed`, `warn_if_needed`.

Dependencies:
- GAS core APIs and DWARF hook.
- CRX opcode/register metadata from `opcode/crx.h`.
- ELF relocation constants from `elf/crx.h`.

Integration role:
- Provides CRX-specific opcode-template matching and relocation selection such as `REL8/16/24/32`, `IMM16/32`, `REGREL12/22/28/32`, `ABS32`.
- Supports register-list syntax by converting `{...}` lists into bitmask immediates before normal operand parsing.
- Uses assembler relaxation for variable-size branches.

Risks:
- Like CR16, this code depends on global mutable backend state and opcode-table ordering.
- `preprocess_reglist` mixes syntax transformation, semantic validation, and instruction-type branching; errors here affect push/pop-like encodings materially.
- `check_range` has CRX-specific mapped immediate rules (`DISPU4`, `CST4`, upper-64KB mapping) that are easy to break if opcode flags change.
- `handle_LoadStor` identifies subfamilies by textual patterns such as `")+”` and `"$"`, so syntax changes would be brittle.
- `md_apply_fix` is intentionally limited because `linkrelax` is enabled; assumptions about which relocations reach it are important.

Study notes:
- Compare against CR16: the overall architecture is similar, but CRX adds coprocessor registers, mapped immediates, and register-list preprocessing.
- The most useful tables to inspect next are `crx_instruction`, `crx_optab`, `crx_cst4_map`, and register tables in `opcode/crx.h`.

## `sources/binutils-gdb/gas/config/tc-crx.h`
Purpose: CRX target header defining GAS integration macros for target identity, relaxation, relocation forcing, `.cons` relocation behavior, and instruction alignment checks.

Important symbols/configuration:
- Target identity: `TARGET_FORMAT "elf32-crx"`, `TARGET_ARCH bfd_arch_crx`, little-endian.
- Relocation policy: `TC_FORCE_RELOCATION(crx_force_relocation)`, `tc_fix_adjustable(fixP) 0`.
- Relaxation integration: `TC_GENERIC_RELAX_TABLE md_relax_table`, `TC_LINKRELAX_FIXUP(seg) (seg->flags & SEC_ALLOC)`.
- `.cons` relocation override: `TC_CONS_FIX_NEW` maps 1/2/4-byte constants to `BFD_RELOC_CRX_NUM8/16/32`.
- Code invariants: `DWARF2_LINE_MIN_INSN_LENGTH 2`, `md_frag_check` enforces 2-byte instruction alignment.
- Misc: `WORKING_DOT_WORD`, `LOCAL_LABEL_PREFIX '.'`, `md_undefined_symbol(s) 0`.

Dependencies:
- Expects `crx_force_relocation` and `md_relax_table` from `tc-crx.c`.

Integration role:
- Ensures CRX numeric data directives use CRX-specific relocation numbers rather than generic BFD relocs.
- Tells generic GAS not to adjust relocations away, preserving linker-relaxation semantics.

Risks:
- `TC_LINKRELAX_FIXUP` fixes all allocated sections, not just code, so behavior differs slightly from CR16’s narrower rule.
- Because `TC_CONS_FIX_NEW` is macro-based and ignores `RELOC`, callers must rely on CRX size-derived relocation semantics.

Study notes:
- This is the compact summary of CRX backend policy; read it before the C file to understand why fixups and alignment are treated conservatively.
