## `sources/binutils-gdb/gas/config/tc-arc.c`

Purpose: ARC target backend for GAS. It owns ARC instruction parsing, opcode lookup, pseudo-op handling, CPU/feature selection, relocation/fixup generation, instruction relaxation, ELF attribute emission, DWARF hooks, extension instruction/register directives, and ARC-specific symbol/label rules.

Important symbols/configuration:
- Frontend tables and options:
  - `md_pseudo_table` registers `.cpu`, `.lcomm`, `.arc_attribute`, `.extinstruction`, `.extcoreregister`, `.extauxregister`, `.extcondcode`, TLS helper pseudos.
  - `md_longopts` / `md_parse_option()` implement `-mcpu`, endianness, `-mrelax`, ISA feature toggles, and deprecated compatibility flags.
  - `cpu_types[]` is populated from `elf/arc-cpu.def`; `selected_cpu`, `mach_selection_mode`, `cl_features`, `relaxation_state` drive global target behavior.
- Parsing and opcode matching:
  - `tokenize_arguments()`, `tokenize_flags()`, `parse_reloc_symbol()` convert source text into `expressionS` and `arc_flags`.
  - `arc_opcode_hash`, `arc_insert_opcode()`, `arc_find_opcode()`, `find_opcode_match()` implement mnemonic-to-variant resolution.
  - `find_special_case_*()` rewrites pseudo-instructions and mnemonic-suffixed flag forms before normal matching.
- Instruction construction:
  - `struct arc_insn` carries encoded bits, LIMM, fixups, length, and relaxability.
  - `assemble_insn()` maps parsed operands/flags to `arc_operands`/`arc_flag_operands`, chooses relocations, creates up to `MAX_INSN_FIXUPS`, and enforces delay-slot restrictions.
  - `insert_operand()` is the central range/alignment/bitfield inserter.
- Relaxation:
  - `md_relax_table` and `arc_relaxable_insns[]` define shrink/grow paths such as `bl_s <-> bl`, `mov_s -> mov -> limm`.
  - `relax_insn_p()`, `emit_insn1()`, `md_estimate_size_before_relax()`, `md_convert_frag()` integrate with GAS machine-dependent frag relaxation.
- Relocations/fixups:
  - `arc_reloc_op[]` maps `@gotoff`, `@gotpc`, `@plt`, `@sda`, TLS forms, etc.
  - `apply_fixups()`, `md_apply_fix()`, `tc_gen_reloc()`, `md_pcrel_from_section()` implement ARC-specific relocation semantics, including middle-endian instruction/LIMM layout via `md_number_to_chars_midend()`.
- Attributes and extensions:
  - `.extinstruction` / `.ext*register` write `.arcextmap` records and update in-memory opcode/register tables.
  - `arc_set_public_attributes()` synthesizes ELF ARC attributes from actual instruction/reloc usage (`pic_option`, `sda_option`, `tls_option`, `rf16_only`, `mpy_option`).

Dependencies:
- GAS core: `as.h`, `subsegs.h`, frag/fixup/symbol/expression APIs, pseudo-op plumbing, DWARF CFI helpers.
- ARC opcode metadata from `opcode/arc.h`, `opcode/arc-attrs.h`, `../opcodes/arc-ext.h`.
- ELF/BFD ARC definitions from `elf/arc.h` and relocation lookup APIs.

Integration role:
- This is the target’s main assembler implementation file. `md_begin()`, `md_assemble()`, `md_apply_fix()`, `md_convert_frag()`, `md_show_usage()`, `arc_md_finish()`, and related hooks are the entry points GAS invokes while assembling ARC source into ELF objects.

Risks:
- Heavy reliance on global mutable state (`selected_cpu`, feature bits, last-instruction tracking, extension tables) makes ordering important and can hide cross-line interactions.
- Fixup handling is subtle: internal negative relocation codes, middle-endian encoding, and special TLS/GOT/PLT cases create a high regression surface.
- Relaxation correctness depends on parallel tables staying aligned: `md_relax_table`, `arc_relaxable_insns[]`, `arc_relax_opcodes`, and operand subtype expectations.
- Several comments note BFD relocation size mismatches and workarounds; this is a maintenance hotspot.
- Parsing mutates token arrays during matching/pseudo expansion; correctness depends on careful restoration paths.

Study notes:
- Read the control flow in this order: `md_begin()` -> `md_assemble()` -> `assemble_tokens()` -> `find_opcode_match()` -> `assemble_insn()` -> `emit_insn()` -> `md_apply_fix()` / relaxation hooks.
- Track three operand layers separately: parsed `expressionS`, opcode metadata `arc_operands`, emitted `arc_fixup`.
- ZOL validation is not generic branch logic; it is implemented by symbol flags plus `arc_frob_label()` / `check_zol()` using `arc_last_insns`.
- Extension directives affect both emitted metadata (`.arcextmap`) and active assembler tables, so they are not passive annotations.

## `sources/binutils-gdb/gas/config/tc-arc.h`

Purpose: ARC GAS target configuration header. It binds the ARC backend into generic GAS through macros, hook declarations, relaxation payload types, symbol flag definitions, CFI integration, and target-format/endian defaults.

Important symbols/configuration:
- Target identity and format:
  - `TC_ARC`, `TARGET_ARCH`, `TARGET_FORMAT`, `DEFAULT_TARGET_FORMAT`, `DEFAULT_BYTE_ORDER`.
  - `arc_target_format` is externalized because command-line options can switch endianness.
- GAS behavior toggles:
  - `LOCAL_LABELS_FB`, `DIFF_EXPR_OK`, `WORKING_DOT_WORD`, `NEED_INDEX_OPERATOR`, `REGISTER_PREFIX '%'`.
  - `LISTING_HEADER`, `LISTING_WORD_SIZE`, `MAX_MEM_FOR_RS_ALIGN_CODE`.
- Hook macros into `tc-arc.c`:
  - `MD_PCREL_FROM_SECTION`, `HANDLE_ALIGN`, `TC_CONS_FIX_NEW`, `tc_fix_adjustable`, `md_parse_name`, `obj_adjust_symtab`, `md_finish`, `md_end`.
  - `TC_VALIDATE_FIX` and `TC_VALIDATE_FIX_SUB` preserve specific PIC/TLS relocations for the linker instead of letting generic GAS fold them away.
- ARC symbol metadata:
  - `TC_SYMFIELD_TYPE unsigned int`, `ARC_FLAG_ZOL`, `ARC_FLAG_AUX`, `ARC_GET_FLAG`, `ARC_SET_FLAG`, `tc_frob_label`.
- Relaxation payload:
  - `struct arc_flags` stores parsed flag text plus resolved `arc_flag_operand*`.
  - `struct arc_relax_type` stores `pcrel`, operand tokens, and flags so a relaxable instruction can be reassembled later in `md_convert_frag()`.
- DWARF/CFI:
  - `DWARF2_DEFAULT_RETURN_COLUMN 31`, `DWARF2_CIE_DATA_ALIGNMENT (-4)`, `TARGET_USE_CFIPOP`.
  - Hooks `tc_cfi_frame_initial_instructions` and `tc_regname_to_dw2regnum`.
- NOP encodings:
  - `NOP_OPCODE_S` and `NOP_OPCODE_L` are used for alignment/code fill.

Dependencies:
- Includes `opcode/arc.h` for ARC opcode/flag/operand constants and uses many generic GAS/BFD types through declarations (`fragS`, `fix`, `expressionS`, `bfd_reloc_code_real_type`, `symbolS`).

Integration role:
- This header is the contract between generic GAS infrastructure and the ARC backend implementation. Most ARC-specific behavior is enabled here by macro overrides rather than direct calls from generic code.

Risks:
- Macro-heavy integration means behavior is distributed between preprocessor hooks and `tc-arc.c`; understanding a code path requires checking both.
- `TC_VALIDATE_FIX` / `TC_VALIDATE_FIX_SUB` encode policy in macros, so relocation-preservation bugs can be easy to miss during refactors.
- Endianness constants are locally redefined; any mismatch with surrounding assumptions would affect object encoding broadly.

Study notes:
- Use this file as the map of which generic GAS extension points ARC overrides.
- Pair each macro hook with its implementation in `tc-arc.c`; that gives the real target lifecycle.
- `struct arc_relax_type` is especially important because it explains how ARC preserves enough semantic information to rebuild instructions after generic relaxation decisions.
