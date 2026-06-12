# Research: sources/gcc/gcc/config/nds32/nds32-md-auxiliary.cc

## Purpose
This file is the large utility layer behind the NDS32 machine description. It provides helper routines for RTL expansion, instruction splitting, stack frame save/restore emission, assembly template selection, conditional-branch lowering, jump-table output, unaligned access expansion, PIC/ICT/TLS address legalization, and a collection of small target-specific utilities shared across many MD patterns.

## Important APIs/Data Structures
- Small utility helpers:
  - `nds32_regno_to_enable4`
  - `nds32_byte_to_size`
  - `nds32_inverse_cond_code`
  - `nds32_cond_code_str`
  - `nds32_valid_smw_lwm_base_p`
  - `nds32_di_high_part_subreg`
  - `nds32_di_low_part_subreg`
- Control-flow and comparison expansion:
  - `nds32_expand_cbranch`
  - `nds32_expand_cstore`
  - `nds32_expand_float_cbranch`
  - `nds32_expand_float_cstore`
  - `nds32_expand_movcc`
  - `nds32_expand_float_movcc`
  - `output_cond_branch`
  - `output_cond_branch_compare_zero`
- Shift and bitfield support:
  - `nds32_split_shiftrtdi3`
  - `nds32_split_ashiftdi3`
  - `nds32_split_ashiftrtdi3`
  - `nds32_split_lshiftrtdi3`
  - `nds32_split_rotatertdi3`
  - `nds32_expand_extv`
  - `nds32_expand_insv`
- Stack frame and register-save emitters:
  - `nds32_emit_push_fpr_callee_saved`
  - `nds32_emit_pop_fpr_callee_saved`
  - `nds32_emit_v3pop_fpr_callee_saved`
  - `nds32_output_stack_push`
  - `nds32_output_stack_pop`
  - `nds32_output_return`
- Memory/instruction formatting helpers:
  - `nds32_mem_format`
  - `nds32_output_16bit_store/load`
  - `nds32_output_32bit_store/load/load_s`
  - `nds32_output_float_load/store`
  - `nds32_output_double`
  - `nds32_expand_unaligned_load/store`
- Dispatch/jump-table/call emission:
  - `nds32_output_casesi_pc_relative`
  - `nds32_output_casesi`
  - `nds32_output_call`
- Symbol/addressing support:
  - `nds32_legitimize_pic_address`
  - `nds32_expand_pic_move`
  - `nds32_legitimize_ict_address`
  - `nds32_expand_ict_move`
  - `nds32_indirect_call_referenced_p`
  - `nds32_long_call_p`
  - `nds32_tls_referenced_p`
  - `nds32_legitimize_tls_address`
  - `nds32_expand_tls_move`
  - `nds32_output_tls_desc`
  - `nds32_output_tls_ie`
  - `nds32_output_symrel`
- Miscellaneous transformation helpers:
  - `nds32_expand_constant`
  - `nds32_need_split_sms_p`
  - `nds32_output_sms`
  - `nds32_split_sms`
  - `nds32_spilt_doubleword`

## Control Flow
- The file does not implement one single algorithm; it is a library of hook bodies and helper routines invoked from many machine-description patterns.
- Comparison lowering is a representative path:
  - `nds32_expand_cbranch` inspects the RTL comparison code and operand shapes.
  - Zero-comparisons that map directly to architectural branch opcodes return `EXPAND_CREATE_TEMPLATE` so the MD template can be emitted normally.
  - Other comparisons synthesize alternate sequences, usually through `slt`-style compare materialization plus conditional branches or conditional moves.
  - Final assembly selection happens in `nds32_output_cbranchsi4_*`, which chooses 16-bit vs 32-bit encodings, short vs long-jump forms, and special register-5 encodings based on instruction length and constraints.
- Stack save/restore is another central flow:
  - `nds32_output_stack_push/pop/return` inspect `cfun->machine` state to decide whether to use variadic-register saves, EH register saves, `push25/pop25`, or generic multiple-register push/pop syntax.
  - FPU save/restore helpers emit explicit frame-related moves and attach DWARF CFA notes when needed.
- Unaligned access expansion works by decomposing a multi-byte load/store into byte operations and reassembling or disassembling values with shifts and ORs. `DImode` and vector modes require additional subregister handling.
- PIC/ICT/TLS address legalization rewrites symbolic operands into target-specific relocation-bearing RTL:
  - PIC local symbols become `@GOTOFF` plus `$gp`.
  - PIC external symbols become `@GOT` memory loads.
  - ICT symbols are lowered into `@ICT` sequences.
  - TLS models branch into GD/LD, IE, or LE sequences with different emitted patterns and optional relax-group annotations.
- Jump-table output helpers emit assembly directly, choosing PC-relative or absolute table access based on the jump-table pattern and PIC mode.

## Dependencies
- Core GCC RTL infrastructure: `rtx`, `rtx_insn`, `machine_mode`, `emit_insn`, `emit_move_insn`, `expand_binop`, `emit_cmp_and_jump_insns`, `force_reg`, `gen_label_rtx`, `which_alternative`, `get_attr_length`, `cfun->machine`, `REG_NOTES`, `RTX_FRAME_RELATED_P`.
- Generated NDS32 MD constructors such as `gen_uwext`, `gen_wext`, `gen_cmovnsi`, `gen_unaligned_loadsi`, `gen_tls_desc`, `gen_tls_ie`, `gen_tls_le`, `gen_sym_got`, and many others.
- ABI and relocation state: `flag_pic`, `pic_offset_table_rtx`, TLS model tags, relax-group IDs, and function attributes like `indirect_call`.
- Target feature/config macros including `TARGET_16_BIT`, `TARGET_RELAX_HINT`, `NDS32_V3PUSH_AVAILABLE_P`, and code-model selectors.
- Assembler output helpers: `output_asm_insn`, direct string formatting with `snprintf`.

## Integration Points
- This file is shared backend glue between NDS32 `.md` instruction definitions and GCC's generic expansion/output pipeline.
- Many functions are clearly referenced from MD comments or naming conventions: expansion hooks return `EXPAND_*` results, output hooks return asm strings, and splitter helpers build the multi-insn sequences that `.md` patterns delegate to.
- Frame-related helpers integrate tightly with `cfun->machine` bookkeeping and unwind metadata generation.
- PIC/ICT/TLS helpers encode the target's relocation model and therefore sit directly on the ABI boundary between compiler and assembler/linker.
- Unaligned load/store and multi-register move helpers complement separate machine-description files for multiple-load/store and special instruction encodings.

## Risks
- This file concentrates a large amount of backend policy in one compilation unit; regressions can span code generation, unwinding, TLS, PIC, and instruction selection simultaneously.
- Many helpers emit raw assembly templates with hand-built strings. Small operand-order or constraint mismatches can silently generate wrong code.
- Several decisions depend on instruction length (`get_attr_length`) or `which_alternative`, so changes in machine-description alternatives can invalidate assumptions here.
- Stack and FPU save/restore logic is sensitive to `cfun->machine` layout accounting; any mismatch with frame-size computation risks broken unwind info or corrupted restores.
- TLS/PIC/ICT logic has multiple relocation forms and relax-hint paths; these are easy to regress because correctness depends on external assembler/linker semantics as well as GCC RTL correctness.
- The function `nds32_spilt_doubleword` is misspelled in its identifier, which is harmless by itself but is a maintenance smell in an already dense file.

## Test/Build Signals
- The file uses `gcc_assert` and `gcc_unreachable` in many helpers, so internal contract violations tend to fail loudly during compiler testing.
- It is highly coupled to generated instruction patterns and target attributes; missing or signature-changed MD patterns should surface as compile-time or expansion-time breakage.
- Behavior is heavily optimization- and target-feature-dependent, so meaningful coverage requires matrix testing across `-m` target options, PIC/TLS modes, 16-bit vs 32-bit encodings, and frame-layout variants.
- There are no local tests in the file. Reliable validation depends on assembly comparison tests, unwind tests, TLS relocation tests, and execution tests for affected instructions.
