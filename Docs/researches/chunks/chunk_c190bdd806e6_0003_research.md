# Chunk Research: chunk_c190bdd806e6_0003

Source path: `sources/gcc/gcc/config/s390/s390.cc`
Line range: 17961-19188

## Scope

This chunk covers the final S/390 backend hooks and target initializer wiring in `s390.cc`. It includes code-end assembly emission for indirect-branch thunks/tables, scheduling dependency repair for epilogues, inline asm operand adjustment, constant vector permutation expansion, NOCE profitability, C floating mode and `_BitInt` metadata hooks, and the final `targetm` hook table.

The first line of the chunk is a closing brace from the previous definition, so the first complete API in this chunk starts at `s390_code_end`.

## APIs and Entry Points

- `s390_code_end()`: implements `TARGET_ASM_CODE_END`. Emits delayed indirect branch thunk functions for register numbers 1 through 15 and, when `TARGET_INDIRECT_BRANCH_TABLE` is enabled, emits per-option branch table sections containing PC-relative `.long label-.` entries.
- `s390_case_values_threshold()`: implements `TARGET_CASE_VALUES_THRESHOLD`. Raises the case-values threshold to `20` when indirect branch prediction is disabled for jumps; otherwise delegates to `default_case_values_threshold()`.
- `s390_sched_dependencies_evaluation(rtx_insn *head, rtx_insn *tail)`: implements `TARGET_SCHED_DEPENDENCIES_EVALUATION_HOOK`. Adds a backend anti-dependence between frame-pointer (`r11`) and stack-pointer (`r15`) restores from FPRs in epilogues to preserve CFI-sensitive order.
- `s390_shift_truncation_mask(machine_mode mode)`: implements `TARGET_SHIFT_TRUNCATION_MASK`; reports a `63` mask for `SImode` and `DImode` integer shifts, and `0` otherwise.
- `f_constraint_p(const char *constraint)`: local helper that recognizes inline asm constraints containing `f` but not `v`, accounting for braced hard-register forms and multi-character constraint lengths.
- `s390_hard_fp_reg_p(rtx x)`: local helper that identifies a hard floating-point register operand by checking `REG_P`, `HARD_REGISTER_P`, `REG_ATTRS`, assembler-name availability, and a `*f` assembler-name prefix.
- `s390_md_asm_adjust(...)`: implements `TARGET_MD_ASM_ADJUST`. Handles `=@cc` inline asm outputs and adjusts `TFmode` long-double asm operands with `f` constraints when VXE stores long doubles in vector registers.
- `expand_vec_perm_d`: local descriptor for constant vector permute expansion. Carries `target`, `op0`, `op1`, byte-sized permute indices, vector mode, element count, testing mode, and whether the mask only references one operand.
- `expand_perm_with_merge(...)`: recognizes fixed permute masks expressible as S/390 vector merge-high/merge-low operations and emits `s390_expand_merge`.
- `expand_perm_with_pack(...)`: recognizes truncating pack permutations and emits generated `vec_pack_trunc` patterns.
- `expand_perm_with_vpdi(...)`: recognizes two-element doubleword permutations expressible with `vpdi` immediates `1` and `4`, including operand swap and single-operand cases.
- `is_reverse_perm_mask(...)` and `expand_perm_reverse_elements(...)`: detect and emit vector element reversal patterns for supported 128-bit vector modes.
- `expand_perm_as_a_vlbr_vstbr_candidate(...)`: recognizes byte-reversal masks on `V16QImode` under `TARGET_VXE2` and emits `bswap` vector patterns as candidates that later RTL passes or splitters can turn into load/store byte-reverse forms.
- `expand_perm_as_replicate(...)`: recognizes splat-style masks and emits vector load-and-replicate or vector splat patterns.
- `vectorize_vec_perm_const_1(...)`: local dispatcher that tries reverse, merge, pack, `vpdi`, byte-reverse candidate, then replicate expansion in priority order.
- `s390_vectorize_vec_perm_const(...)`: implements `TARGET_VECTORIZE_VEC_PERM_CONST`. Validates mode constraints, builds `expand_vec_perm_d` from `vec_perm_indices`, records whether only one input vector is referenced, then delegates to the dispatcher.
- `s390_noce_conversion_profitable_p(...)`: implements `TARGET_NOCE_CONVERSION_PROFITABLE_P`. For speed-optimized code, treats a noce sequence as profitable if it contains an integer or floating `IF_THEN_ELSE` assignment no wider than one word; otherwise delegates to the default hook.
- `s390_c_mode_for_floating_type(enum tree_index ti)`: implements `TARGET_C_MODE_FOR_FLOATING_TYPE`; maps `long double` to `TFmode` or `DFmode` depending on `TARGET_LONG_DOUBLE_128`.
- `s390_bitint_type_info(int n, struct bitint_info *info)`: implements `TARGET_C_BITINT_TYPE_INFO`; only supports `_BitInt` on 64-bit targets, selects QI/HI/SI/DI limb modes by width, records big-endian full-extension semantics.
- Final `TARGET_*` macro assignments and `struct gcc_target targetm = TARGET_INITIALIZER`: binds this file's S/390 implementations into GCC's backend target hook table.

## Control Flow

`s390_code_end` runs after file assembly output. It first iterates register numbers `1..15`, checking `indirect_branch_z10thunk_mask` and `indirect_branch_prez10thunk_mask` bits and emitting corresponding thunk functions. It then optionally iterates all indirect-branch table option buckets, skips empty buckets, switches to the named section, generates each internal label, and writes `.long label-.` records.

`s390_sched_dependencies_evaluation` exits unless a frame pointer is needed and epilogue generation is complete. It skips leading debug insns, scans backward from `tail` to `head`, finds frame-related single-set insns that restore `HARD_FRAME_POINTER_REGNUM` and `STACK_POINTER_REGNUM` from FP registers, and finally adds `REG_DEP_ANTI` from the `r11` restore to the `r15` restore if both were found.

`s390_md_asm_adjust` has two passes. The output pass first rewrites a single valid `=@cc` output to a `=c` CC register output and records an after-asm sequence that converts `CCRAWmode` to the user's `SImode` destination using `UNSPEC_CC_TO_INT`. In VXE mode, it also rewrites `TFmode` outputs constrained to FPRs from vector-register representation into `FPRX2mode`, emitting either a partial hard-register fixup with `gen_vec_permiv2df` or a generated pseudo-register copy through `gen_fprx2_to_tf`. The input pass, only in VXE mode, rewrites `TFmode` FPR-constrained inputs from vector registers into `FPRX2mode`, either using a hard-register second-half fixup or `gen_tf_to_fprx2`.

The vector permute control path starts at `s390_vectorize_vec_perm_const`. It rejects mixed result/input modes and unsupported/non-16-byte vector modes, builds a local descriptor, copies the selector indices after asserting they are in `[0, 2*nelt)`, marks `only_op0` or `only_op1` when possible, and then calls `vectorize_vec_perm_const_1`. In testing mode (`target == NULL_RTX`), the helpers return availability without emitting insns. In emission mode, helpers may force operands into registers, reinterpret operands via subregs, and emit generated RTL patterns.

The final target hook block is linear preprocessor wiring. It repeatedly `#undef`s default hook macros and `#define`s them to S/390-specific functions or generic hooks before instantiating `targetm`.

## State and Data Mutations

- Reads global mitigation state: `indirect_branch_z10thunk_mask`, `indirect_branch_prez10thunk_mask`, `indirect_branch_table_label_no`, `indirect_branch_table_name`, `indirect_branch_table_label`, and target feature macros such as `TARGET_INDIRECT_BRANCH_TABLE`.
- Writes assembly output through `asm_out_file`, `switch_to_section`, `get_section`, `ASM_GENERATE_INTERNAL_LABEL`, and `assemble_name_raw`.
- Reads global compilation/scheduling state: `frame_pointer_needed`, `epilogue_completed`, frame-related RTL flags, hard register numbers, and FP register predicates.
- `s390_md_asm_adjust` mutates the inline asm operand vectors in place: `outputs`, `inputs`, `input_modes`, and `constraints`. It reads `clobbered_regs` to diagnose CC conflicts and returns an after-asm instruction sequence for delayed conversion of adjusted outputs.
- Vector permute helpers are mostly stateless pattern recognizers. Emission paths produce RTL side effects via `emit_insn` or `emit_move_insn`; testing paths are side-effect-free except for ordinary local computation.
- `s390_bitint_type_info` writes all fields used by GCC's `_BitInt` support: `limb_mode`, `abi_limb_mode`, `big_endian`, and `extended`.
- The `TARGET_*` macro block mutates preprocessor state and determines the contents of the global `targetm` structure.

## Dependencies

This chunk depends heavily on GCC middle-end/backend APIs:

- RTL and instruction APIs: `rtx`, `rtx_insn`, `single_set`, `SET_DEST`, `SET_SRC`, `REG_P`, `FP_REG_P`, `REGNO`, `emit_insn`, `emit_move_insn`, `force_reg`, `simplify_gen_subreg`, `gen_rtx_REG`, `gen_rtx_SET`, `gen_rtx_UNSPEC`, `gen_rtvec`, `memory_operand`, and `adjust_address`.
- Scheduling APIs: `DEBUG_INSN_P`, `NEXT_INSN`, `PREV_INSN`, `INSN_P`, `RTX_FRAME_RELATED_P`, and `add_dependence`.
- Inline asm constraint parsing: `parse_output_constraint`, `parse_input_constraint`, `CONSTRAINT_LEN`, `TEST_HARD_REG_BIT`, `CC_REGNUM`, `CCRAWmode`, and `UNSPEC_CC_TO_INT`.
- Tree/type APIs: `REG_EXPR`, `HAS_DECL_ASSEMBLER_NAME_P`, `DECL_ASSEMBLER_NAME_SET_P`, `DECL_ASSEMBLER_NAME`, `IDENTIFIER_POINTER`, `TI_LONG_DOUBLE_TYPE`, and `default_mode_for_floating_type`.
- Mode/target predicates: `TARGET_VXE`, `TARGET_VXE2`, `TARGET_64BIT`, `TARGET_LONG_DOUBLE_128`, `s390_vector_mode_supported_p`, `VECTOR_MODE_P`, `GET_MODE_SIZE`, `GET_MODE_NUNITS`, `GET_MODE_INNER`, `GET_MODE_UNIT_SIZE`, `GET_MODE_CLASS`, and `GET_MODE_SIZE`.
- Generated S/390 pattern emitters: `gen_vec_permiv2df`, `gen_fprx2_to_tf`, `gen_tf_to_fprx2`, `gen_vpdi1`, `gen_vpdi4`, `gen_eltswap*`, `gen_bswap*`, `maybe_gen_vec_splats`, `maybe_gen_vec_splat`, `maybe_code_for_vec_splat`, and `GEN_FCN(CODE_FOR_vec_pack_trunc_*)`.
- Earlier same-file S/390 helpers referenced from this chunk include `s390_output_indirect_thunk_function`, `s390_expand_merge`, `s390_vector_mode_supported_p`, many target hook implementations assigned in the macro table, and cost/address/ABI/prologue/builtin helpers defined outside this line range.
- GCC default hooks used as fallbacks include `default_case_values_threshold`, `default_noce_conversion_profitable_p`, and numerous `hook_*` functions in the target initializer.

## Risks and Edge Cases

- `s390_code_end` assumes the thunk masks use bits for register numbers 1 through 15. Register 0 is intentionally skipped here; the reason is outside this chunk.
- Indirect branch table output uses a fixed `char label_start[32]`; correctness depends on `ASM_GENERATE_INTERNAL_LABEL` producing labels within that local buffer for the configured label prefixes and indices.
- `s390_sched_dependencies_evaluation` is narrowly targeted at frame-related restores from FPRs. If future epilogue restore forms do not satisfy `single_set`, `REG_P(SET_DEST)`, and `FP_REG_P(SET_SRC)`, the CFI-preserving anti-dependence would not be installed.
- The inline asm CC output path allows exactly one bare `=@cc` output and diagnoses suffixes, duplicates, and clobber conflicts. The conversion requires an `SImode` destination; other user-visible integer types are rejected.
- `f_constraint_p` treats constraints containing both `f` and `v` as vector constraints, relying on LRA choosing the widest register class. Changes in constraint parsing or register-class preference could affect long-double asm adjustment.
- `s390_hard_fp_reg_p` identifies hard FPRs by assembler-name prefix `*f`, so it relies on the surrounding compiler machinery preserving that naming convention for explicit hard-register asm operands.
- VXE `TFmode` asm adjustments emit special second-half copies for hard FPRs because normal subreg validation rejects part of `TFmode` in FPR class. This is sensitive to `s390_can_change_mode_class` behavior outside this chunk.
- Vector permute recognition is exact-mask based. Unsupported but semantically equivalent masks fall through to generic handling outside this hook.
- `expand_perm_with_vpdi` comments say only `V2DI` and `V2DF` are supported, but the actual guard is `d.nelt != 2`; the accepted modes are constrained indirectly by the caller and generated pattern availability.
- `expand_perm_as_a_vlbr_vstbr_candidate` deliberately emits candidate `bswap` vector insns even though the vectorizer hook operates on registers. Later passes or splitters must legalize or reverse these candidates if memory operands are not formed.
- `expand_perm_as_replicate` testing mode only checks for `vec_splat` availability, while emission mode may first try `vec_splats` from memory. This means testing answers are conservative around load-and-replicate-only opportunities.
- The target hook table contains a likely typo-looking name, `s300_set_up_by_prologue`, assigned to `TARGET_SET_UP_BY_PROLOGUE`. Whether this is intentional or a real typo must be resolved against definitions outside this chunk.
- The hook table repeats `TARGET_SCALAR_MODE_SUPPORTED_P`; this may be harmless duplication, but the surrounding target initialization history is outside this chunk.

## Unresolved Cross-Chunk References

- The preceding function ending at line 17961 is not visible here; its purpose and any state it leaves for `s390_code_end` are unknown from this chunk alone.
- Definitions and invariants for indirect-branch mitigation globals and `s390_output_indirect_thunk_function` are outside this chunk.
- Generated RTL patterns used by asm and vector expansion live in machine description files, not in this chunk.
- `s390_expand_merge` and the earlier vector compare/init helpers are referenced but defined earlier in `s390.cc`.
- The many hook implementations assigned in the final macro table are mostly outside this chunk; this chunk only records the binding, not their behavior.
- ABI and feature-option meanings for `TARGET_VXE`, `TARGET_VXE2`, `TARGET_LONG_DOUBLE_128`, `TARGET_64BIT`, `S390_USE_TARGET_ATTRIBUTE`, and assembler feature macros must be resolved from option definitions and earlier chunks.
- The correctness of `TARGET_MAX_ANCHOR_OFFSET 0xfff` depends on S/390 floating-point instruction displacement constraints described elsewhere.
- The intent of `s300_set_up_by_prologue` requires checking its declaration/definition outside this range.
