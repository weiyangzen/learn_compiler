# Research: sources/binutils-gdb/gas/config/tc-arc.h

Source group: `group-000176-c2c5e30c687d`
Grouped report: `Docs/researches/groups/group-000176-c2c5e30c687d_research.md`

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
