# Chunk Research: chunk_4cfd4162b6e5_0002

Source: `sources/gcc/gcc/config/i386/i386-expand.cc`  
Line range: 9222-18007

## Scope Notes

This chunk starts inside the tail of `decide_alg` and ends inside `ix86_expand_vector_init_one_nonzero`. It covers the bulk of x86 string/memory expansion, call expansion, builtin expansion dispatch, and the first vector broadcast/initialization helpers. Definitions called from this range but located before or after it are noted as cross-chunk references.

## APIs And Entry Points

- `decide_alignment(int align, enum stringop_alg alg, int expected_size, machine_mode move_mode)` chooses destination alignment for string operations, with special PentiumPro REP behavior, size optimization, already-known alignment, and tiny-block exceptions.
- `promote_duplicated_reg(machine_mode mode, rtx val)` and `promote_duplicated_reg_to_size(...)` materialize repeated-byte scalar or vector values for memset paths, using constants, shifts/ORs, multiplication, or `ix86_expand_vector_init_duplicate`.
- `ix86_copy_addr_to_reg(rtx addr)` canonicalizes memory addresses into pointer registers, including x32 DImode-to-SImode TLS truncation through a subreg.
- `ix86_expand_set_or_cpymem(...)` is the main inline expansion API for memcpy/memset-like operations. It selects an algorithm, emits prologue/alignment logic, optional dynamic libcall fallback, loop/REP/vector body, and epilogue.
- `ix86_expand_movmem(rtx operands[])` expands memmove in 64-bit non-size-optimized builds using overlapping loads/stores, unrolled cases, and direction-dependent loops for large overlapping regions.
- `ix86_expand_cmpstrn_or_cmpmem(...)` expands `strncmp`/`memcmp` with REP compare only under `TARGET_INLINE_ALL_STRINGOPS` and strict register/string-constant constraints.
- `ix86_expand_strlen(...)` and `ix86_expand_strlensi_unroll_1(...)` expand an inline unrolled strlen loop for zero-terminated strings when enabled and profitable.
- `construct_plt_address(rtx symbol)` computes large-model x86-64 PIC PLT addresses.
- `ix86_expand_call(...)` expands direct/indirect calls, PIC/PLT call targets, x32 GOT handling, ABI-specific clobbers, sanitizer pointer untagging, and call usage notes.
- `ix86_split_simple_return_pop_internal(rtx popc)` lowers 32-bit simple-return-with-pop into pop, stack adjust, CFA notes, and indirect return.
- Builtin helpers include `safe_vector_operand`, `ix86_expand_binop_builtin`, `ix86_expand_multi_arg_builtin`, `ix86_expand_unop_vec_merge_builtin`, `ix86_expand_sse_compare`, `ix86_ssecom_setcc`, `ix86_expand_sse_comi`, `ix86_expand_sse_round`, `ix86_expand_sse_round_vec_pack_sfix`, `ix86_expand_sse_ptest`, `ix86_expand_sse_pcmpestr`, `ix86_expand_sse_pcmpistr`, `fixup_modeless_constant`, `ix86_expand_unsigned_small_int_cst_argument`, `ix86_expand_args_builtin`, `ix86_expand_special_args_builtin`, and `get_element_number`.
- Vector wrapper helpers `ix86_expand_vec_init_builtin`, `ix86_expand_vec_ext_builtin`, and `ix86_expand_vec_set_builtin` bridge x86 MMX/SSE builtins to vector init/extract/set routines.
- `ix86_check_builtin_isa_match(...)` validates builtin ISA requirements, including shared alternatives such as SSE/3DNow, FMA/FMA4, AVX512VL plus newer ISA2 variants, and MMX-with-SSE substitutions.
- `ix86_expand_carry(rtx arg)` emits carry-flag setup from a runtime or constant argument.
- `ix86_expand_builtin(...)` is the central builtin expander dispatcher for CPU queries, ISA checks, special-case builtins, descriptor-table builtins, and final unreachable diagnostics.
- Vector broadcast and duplicate helpers begin with `enum ix86_vec_bcast_alg`, `ix86_vec_bcast_map_simode`, `ix86_vec_bcast_map_simode_cmp`, `ix86_vector_duplicate_simode_const`, `ix86_vector_duplicate_value`, `get_mode_wider_vector`, and `ix86_expand_vector_init_duplicate`.
- `ix86_expand_vector_init_one_nonzero(...)` begins in this chunk and continues past line 18007.

## Control Flow

`ix86_expand_set_or_cpymem` first normalizes alignment and size facts, rejects huge constant counts, obtains address spaces, and asks `decide_alg` for an inline strategy. It then maps algorithms to move modes and unroll factors, computes `size_needed`, performs pending stack adjustment if a dynamic libcall branch may be emitted, and decides alignment. The body is structured as guarded prologue, optional misaligned prologue/epilogue, optional runtime libcall dispatch, alignment prologue, main body, and epilogue. Main bodies route to `expand_set_or_cpymem_via_loop`, `expand_set_or_cpymem_via_rep`, or vector-loop variants. Epilogues route to `expand_setmem_epilogue_via_loop`, `expand_setmem_epilogue`, or `expand_cpymem_epilogue`.

`ix86_expand_movmem` uses a different memmove-oriented strategy. It refuses 32-bit and size-optimized code, chooses a usable move mode from `MOVE_MAX` and probable max size, fully unrolls known-size moves when possible, then emits size-range branches for `< MOVE_MAX`, `<= 2 * MOVE_MAX`, `<= 4 * MOVE_MAX`, `<= 8 * MOVE_MAX`, and larger cases. Large cases compare source and destination addresses, copy forward or backward in 4-vector chunks, and pre-load the opposite end so overlapping source/destination ranges are not corrupted.

The string compare and strlen expanders are conservative. `ix86_expand_cmpstrn_or_cmpmem` rejects most `strncmp` cases unless a constant string bounds the scan, then emits compare patterns and sign-extends the result. `ix86_expand_strlen` delegates to an unrolled 4-byte-at-a-time loop only for zero EOS, inline-all-stringops, and optimization level above 1.

`ix86_expand_call` transforms call targets before emitting `CALL`. It records recursive self-calls, rejects direct calls to interrupt routines, handles PIC/PLT/no-PLT/Mach-O/large-model/x32 GOT forms, sets `%al` for SysV vector argument count, un-tags indirect HWASAN code pointers, builds call/pop parallel RTX if needed, and adds clobber/use notes for no-caller-saved, no-callee-saved, MS ABI, MS-to-SysV thunks, and Mach-O lazy resolver behavior.

Builtin expansion is layered. `ix86_expand_builtin` handles CPU builtins and ISA checking first, then many named special cases directly. If no direct case matches, it routes descriptor ranges to `ix86_expand_special_args_builtin`, `ix86_expand_args_builtin`, `ix86_expand_sse_comi`, `ix86_expand_round_builtin`, PCMP string helpers, or `ix86_expand_multi_arg_builtin`. The helper expanders typically derive operand modes from `insn_data[icode]`, expand tree arguments to RTX, validate immediates, force operands to required registers/memory, emit `GEN_FCN(icode)` patterns, and return the target or zero for void/store builtins.

Vector duplicate control flow first attempts table-driven constant materialization for SImode vectors, then generic `vec_duplicate` recognition, then forced register or constant-pool memory operands. `ix86_expand_vector_init_duplicate` contains mode-specific fast paths, MMX gating, AVX/AVX512/SSE alternatives, recursive widening for narrow integer constants, VEC_CONCAT composition for wider vectors without direct ISA support, and permutation-based broadcasts for some SSE2 cases. The final function in the chunk, `ix86_expand_vector_init_one_nonzero`, has only its setup and early cases visible here; it chooses direct vector-set support for many modes, otherwise starts fallback construction for one nonzero element.

## State And Data

- The string expansion path mutates `count_exp`, `count`, `min_size`, `max_size`, `destreg`, `srcreg`, `dst`, and `src` as prologues and loops consume bytes and update aliasing information.
- Labels such as `label`, `jump_around_label`, `done_label`, range labels, and loop labels encode generated control flow; `LABEL_NUSES` is set for some epilogue labels.
- Global target flags and tuning state heavily influence decisions: `TARGET_INLINE_ALL_STRINGOPS`, `TARGET_INLINE_STRINGOPS_DYNAMICALLY`, `TARGET_ALIGN_STRINGOPS`, `TARGET_MISALIGNED_MOVE_STRING_PRO_EPILOGUES`, `TARGET_64BIT`, `TARGET_SSE*`, `TARGET_AVX*`, `TARGET_AVX512*`, `optimize`, `optimize_size`, `optimize_for_speed`, `ix86_cost`, `ix86_cmodel`, `flag_pic`, and ABI macros.
- Call expansion updates `cfun->machine->recursive_function` and may set `cfun->machine->call_ms2sysv`; it also emits `CALL_INSN_FUNCTION_USAGE`.
- Builtin expansion reads builtin descriptor tables (`bdesc_args`, `bdesc_special_args`, `bdesc_pure_args`, `bdesc_comi`, `bdesc_round_args`, `bdesc_pcmpestr`, `bdesc_pcmpistr`, `bdesc_multi_arg`, `bdesc_cet`) and `ix86_builtins_isa`.
- `ix86_vec_bcast_map_simode` is a sorted static table mapping 32-bit repeated constants to algorithms such as PXOR, PCMPEQ, PABSB, PADDB, word/dword shifts, and shift arguments. It must remain sorted for `bsearch`.
- Many routines construct and depend on RTL condition-code state in `FLAGS_REG`, using modes such as `CCZmode`, `CCCmode`, `CCFPmode`, and `QImode` strict-low-part setcc results.

## Dependencies

- GCC RTL construction/emission APIs: `gen_rtx_*`, `emit_insn`, `emit_jump_insn`, `emit_call_insn`, `emit_move_insn`, `emit_cmp_and_jump_insns`, `emit_label`, `emit_barrier`, `expand_simple_binop`, `expand_binop`, `copy_to_mode_reg`, `force_reg`, `change_address`, `offset_address`, `adjust_address`, and aliasing/address helpers.
- Machine description generated functions and predicates: many `gen_*`, `CODE_FOR_*`, `code_for_*`, `GEN_FCN`, `insn_data`, `recog_memoized`, and operand predicates.
- Tree and builtin metadata APIs: `CALL_EXPR_ARG`, `TREE_TYPE`, `TREE_CODE`, `DECL_MD_FUNCTION_CODE`, `lookup_attribute`, `fndecl_built_in_p`, `gimple_call_*`, `MEM_EXPR`, and type/vector helpers.
- External stringop helpers outside this chunk include `alg_usable_p`, `any_alg_usable_p` setup, `expand_set_or_cpymem_prologue_epilogue_by_misaligned_moves`, `expand_set_or_cpymem_prologue`, `expand_set_or_cpymem_constant_prologue`, `expand_set_or_cpymem_via_loop`, `expand_set_or_cpymem_via_rep`, `expand_setmem_epilogue*`, and `expand_cpymem_epilogue`.
- Vector init/extract/set helpers referenced here but outside this chunk include `ix86_expand_vector_init`, `ix86_expand_vector_extract`, `ix86_expand_vector_set`, `expand_vec_perm_1`, and `expand_vec_perm_broadcast_1`.

## Risks

- The chunk has several mid-function boundaries. The initial `decide_alg` state and the tail of `ix86_expand_vector_init_one_nonzero` are outside this report range, so invariants for those functions are only partially visible.
- String operation correctness depends on tightly coordinated `count_exp`, `min_size`, `max_size`, alignment, and aliasing updates. Off-by-one errors in prologue or epilogue sizing could copy past bounds or skip bytes.
- Dynamic libcall branching must occur after pending stack adjustments; otherwise only the libcall path could see stack fixes. The function explicitly calls `do_pending_stack_adjust`, making this a known hazard.
- Memmove overlap handling relies on loading all source chunks before stores for small ranges, and preloading the protected edge for large forward/backward loops. Changing register pressure, move mode selection, or direction tests could corrupt overlapping moves.
- Builtin expanders accept many immediate fields with mode-specific diagnostics. Incorrect predicate/mode selection can silently emit wrong RTX, trigger ICEs, or misdiagnose valid intrinsics.
- Several paths force specific hard registers, especially keylocker and call ABI code. These depend on target ABI and instruction semantics and are sensitive to clobber modeling.
- `ix86_vector_duplicate_value` temporarily mutates emitted insn sources and saves/restores `recog_data`; this protects splitter contexts, but any future early return around the restore would be risky.
- `ix86_vec_bcast_map_simode` lookup requires sorted keys. Adding constants out of order would break optimized broadcast selection.
- Some memory builtins manually improve alignment metadata. Overstating alignment for instructions that do not actually guarantee aligned pointers could lead to invalid combined instructions or faulting code.

## Unresolved Cross-Chunk References

- The beginning of `decide_alg`, including `algs`, `any_alg_usable_p`, `max`, and algorithm table setup, is before line 9222.
- Low-level string expansion helpers used by `ix86_expand_set_or_cpymem` are outside this chunk and need separate review for exact byte-copy semantics.
- `ix86_expand_round_builtin`, referenced by descriptor dispatch, is not defined in this range.
- Descriptor arrays and builtin function type enums are defined elsewhere; this chunk shows dispatch use but not table population.
- The rest of `ix86_expand_vector_init_one_nonzero` after line 18007 must be reviewed to understand all fallback paths for one-nonzero vector construction.
- Later vector permutation helpers (`expand_vec_perm_*`) are only forward-declared or called here; their behavior is cross-chunk.
