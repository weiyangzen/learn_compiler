# Chunk Research: chunk_5ad6f29bec1d_0004

Source path: `sources/gcc/gcc/config/aarch64/aarch64.cc`
Line range: 24940-33421

## Scope

This chunk covers a large late section of the AArch64 GCC backend. It begins at the tail of vector/SVE immediate operand helpers and then implements SIMD/SVE vector initialization, vector permutation expansion, SVE comparisons, memory block expansion, atomics, load/store-pair peephole helpers, target hooks for modes and attributes, SIMD clone ABI support, memory tagging, straight-line-speculation thunks, register allocation ordering, SME/ZA mode switching, system-register validation, CRC PMULL expansion, floating-point spaceship expansion, target clone version validation, and the beginning of target-specific selftests.

The chunk is mostly backend implementation code rather than one public library API. Its visible APIs are GCC target hooks, `aarch64_*` helpers called by AArch64 `.md` patterns, and one RTL pass constructor.

## APIs and Entry Points

Vector and operand helpers include `aarch64_mov_operand_p`, `aarch64_gen_shareable_zero`, `aarch64_split_simd_shift_p`, `aarch64_simd_gen_const_vector_dup`, `aarch64_simd_scalar_immediate_valid_for_move`, lane and half-vector mask helpers, SVE memory operand predicates for `LD1R`, `LD1RQ`, `LD1RO`, `LDFF1`, `LDNF1`, `LDR/STR`, prefetch, and SVE struct memory, plus `aarch64_sme_ldr_vnum_offset_p`.

Vector construction and permutation entry points include `aarch64_expand_vector_init`, `aarch64_sve_expand_vector_init`, `aarch64_sve_expand_vector_init_subvector`, `aarch64_prepare_sve_int_fma`, `aarch64_prepare_sve_cond_int_fma`, `aarch64_expand_vec_perm`, `aarch64_expand_sve_vec_perm`, `aarch64_vectorize_vec_perm_const`, `aarch64_reverse_mask`, `aarch64_expand_sve_vec_cmp_int`, and `aarch64_expand_sve_vec_cmp_float`.

Atomic and memory expansion APIs include `aarch64_atomic_ool_func`, `aarch64_expand_compare_and_swap`, `aarch64_split_compare_and_swap`, `aarch64_split_atomic_op`, `aarch64_expand_cpymem_mops`, `aarch64_expand_cpymem`, `aarch64_expand_setmem`, and `aarch64_split_dimode_const_store`.

Assembly/output and target hook implementations include `aarch64_asm_preferred_eh_data_format`, `aarch64_declare_function_name`, patchable-function entry emission, alias/external variant PCS output, file-start/end hooks, CFI hooks, `aarch64_output_simd_imm` and wrappers, SVE immediate output, indirect branch/call output, thread-pointer load output, and target capability hooks for vector alignment, misalignment, modes, scalar modes, floating modes, excess precision, `_BitInt`, speculation-safe values, SIMD clones, type attributes, invalid operations, and multilib ABI naming.

SME and mode-switching entry points include `aarch64_optimize_mode_switching`, target mode hooks for SME local state and ZA save-buffer state, `aarch64_md_asm_adjust`, `make_pass_switch_pstate_sm`, and helpers that insert PSTATE.SM switches around calls, landing pads, and nonlocal gotos.

Other exported helpers include system-register validation and retrieval (`aarch64_is_implem_def_reg`, `aarch64_valid_sysreg_name_p`, `aarch64_retrieve_sysreg`), builtin diagnostic reporters in namespace `aarch64`, CRC expansion with PMULL, floating-point spaceship expansion, target-clone version checking, and selftest functions under `CHECKING_P`.

## Control Flow

SIMD move validation first handles symbolic `HIGH`, integer constants, vector constants, GOT/symbol references, SVE `cnt`/`rdvl`, SME `rdsvl`, and tiny absolute symbols. Predicate vector constants are canonicalized before RA to `VNx16BI` where required. Shared-zero creation caches a constant-producing insn in `cfun->machine->advsimd_zero_insn` at function entry.

Advanced SIMD vector initialization chooses between direct constant moves, `DUP`, constant-pool loads, vector concatenation, lane insertion, pair-lane loads, and a recursive even/odd split followed by `ZIP1`. The top-level `aarch64_expand_vector_init` cost-compares the recursive ZIP sequence against a fallback lane-insertion sequence and emits the cheaper one. The SVE initializer has its own heuristics for trailing constants, leading constants via reverse, long runs of the same element, recursive even/odd subdivision, and final `INSR` insertion.

Vector permutation uses a descriptor `expand_vec_perm_d` and a prioritized recognizer chain. It tries local/global reverses, `EXT`, duplicate, `ZIP`, `UZP`, zero-vector `AND`, `TRN`, SVE `SEL`, lane `INS`, SVE2.1 hybrid-VLA block operations, re-encoding to wider element modes, and finally Advanced SIMD or SVE `TBL`. Variable permutations normalize selector indices for wrapping semantics and big-endian lane numbering before emitting table lookups.

SVE comparison expansion maps integer compares through `aarch64_sve_emit_int_cmp`. Floating compares build predicate-mode `UNSPEC_COND_*` RTL and handles unordered/ordered variants by combining or inverting native comparisons. Trapping math affects whether unordered comparisons are materialized separately to preserve exception behavior.

Atomic expansion chooses among LSE instructions, out-of-line libatomic helper calls, or LL/SC loops. Compare-and-swap promotes mismatched acquire/release memory models to preserve acquire semantics, handles QI/HI result widening, emits special strong-zero loops, and has a special TImode mismatch path because 128-bit `LDAXP` is not atomic unless the paired store succeeds. Generic atomic operations split into exclusive-load, operation, exclusive-store retry loops, with final barriers for legacy `__sync` models.

`cpymem`/`setmem` expansion uses MOPS for variable-size, strict-alignment, or large operations when available. Otherwise it emits bounded inline loads/stores using the largest safe integer or vector modes, with overlapping trailing unaligned accesses when allowed. `memmove` emits loads before stores to avoid overwrite hazards; `memcpy` may interleave batches.

Load/store-pair peephole support validates consecutive addresses, volatility, register overlap, register class compatibility, pair-operand encodability, and tuning policy before generating `LDP/STP`. The adjusted-offset path sorts four accesses by address, creates a scratch base, checks pair ranges and alignment, then emits two pair instructions.

SME mode switching is split between generic mode-switch hooks and a later RTL pass. The mode hooks model whether a ZA save buffer exists and whether local SME state is active, inactive for caller/local state, saved for an exception handler, off, or unknown. Backpropagation forces unknown states to become concrete before transitions. `aarch64_mode_emit` generates the transition sequence, detects hard-register clobbers in it, saves live clobbered GPRs/NZCV to pseudos, emits the transition, then restores. `pass_switch_pstate_sm` scans basic blocks after calls/EH/nonlocal-goto information is available, inserts PSTATE.SM switches around calls and abnormal edges, and splits blocks that gained instructions.

System register validation first looks up known register metadata, then accepts implementation-defined names of the form `sN_M_cX_cY_Z`. Retrieval rejects invalid read/write directions, missing 128-bit support when requested, and registers gated off by current ISA flags.

## State and Data Structures

Most persistent state lives in GCC globals and function state: `cfun`, `cfun->machine`, `crtl`, `targetm`, `asm_out_file`, `aarch64_tune_params`, `aarch64_isa_flags`, `aarch64_asm_isa_flags`, selected architecture/tune options, and feature macros such as `TARGET_SVE`, `TARGET_SIMD`, `TARGET_MOPS`, `TARGET_LSE`, `TARGET_MEMTAG`, `TARGET_STREAMING`, and `TARGET_STREAMING_COMPATIBLE`.

The chunk introduces or uses local state structures such as `expand_vec_perm_d`, `atomic_ool_names`, arrays of out-of-line atomic helper names, SLS thunk tables (`aarch64_sls_shared_thunks`, `aarch64_sls_shared_thunks_needed`, `indirect_symbol_names`), and static strings that cache the last emitted `.arch` and `.tune`.

Mode-switching state is represented by `aarch64_mode_entity`, `aarch64_tristate_mode`, and `aarch64_local_sme_state`. The code relies on DF liveness (`df_regs_ever_live_p`, `df_get_live_in`, `HARD_REG_SET`) and special registers such as `ZA_REGNUM`, `ZT0_REGNUM`, `SME_STATE_REGNUM`, `TPIDR2_EL0`, `CC_REGNUM`, `IP0_REGNUM`, predicate registers, and vector registers.

Memory tagging state is driven by sanitizer settings and constants `AARCH64_MEMTAG_GRANULE_SIZE` and `AARCH64_MEMTAG_TAG_BITSIZE`. Tagging expansion tracks base, tagged pointer, byte size, per-granule iteration count, and whether the operation can be unrolled using `STG/ST2G` or must use a loop.

## Dependencies

This code depends on earlier AArch64 helpers in the same file for symbol classification, immediate validation, address classification, lane/endian macros, mode classification, SVE predicate construction, PSTATE/SME register-save helpers, frame state, ABI attributes, and target feature parsing. Important unresolved local callers/callees include `aarch64_classify_address`, `aarch64_simd_valid_mov_imm`, `aarch64_simd_valid_imm`, `aarch64_sve_emit_int_cmp`, `aarch64_sve_fp_pred`, `aarch64_get_asm_isa_flags`, `aarch64_get_arch_string_for_assembler`, `aarch64_fndecl_abi`, `aarch64_fntype_pstate_sm`, `aarch64_cfun_has_state`, and TPIDR2/ZA/ZT0 save-restore helpers.

It also depends heavily on generated instruction-recognition APIs from AArch64 machine descriptions: `gen_aarch64_*`, `code_for_*`, `CODE_FOR_*`, `optab_handler`, `GEN_FCN`, `gen_vcond_mask`, and many `UNSPEC`/`UNSPECV` codes. Changes in `.md` pattern names, predicates, or operand ordering directly affect these helpers.

Generic GCC infrastructure dependencies include RTL constructors and emitters, optabs, tree attributes, diagnostics, target hooks, alias/ELF assembly macros, libfunc registration, cgraph SIMD clone metadata, vector builder APIs, poly-int arithmetic, DF analysis, basic-block utilities, scheduling attributes, memory model helpers, and selftest support.

External architectural dependencies include AArch64 ABI rules for variant PCS, SVE/SME state semantics, MTE memory tagging instructions, MOPS copy/set instructions, LSE atomics, PMULL CRC math, SLS mitigation barriers, BTI/PAC/GCS GNU or AEABI note emission, and DWARF VG polynomial encoding.

## Risks and Fragile Areas

Endian handling is a recurring risk. The chunk has separate big-endian corrections for Advanced SIMD lane numbering, vector initialization, TBL selectors, reverse masks, and mode compatibility, while SVE deliberately avoids some Advanced-SIMD corrections. Mixing those paths can silently corrupt lane order.

Vector init and vec_perm heuristics are cost and pattern sensitive. Some paths emit test sequences for costing, rely on `get_last_insn` not changing in testing mode, or assume only certain vector sizes and modes. Small changes to cost models, available optabs, or mode compatibility can change codegen quality or legality.

Atomic code is correctness-sensitive around memory models and TImode LL/SC behavior. The special acquire/release promotion, `__sync` final barriers, strong-zero loop, and TImode mismatch store-back are all architectural constraints rather than optional optimizations.

SME state transitions are high risk. The mode lattice, backpropagation, liveness-dependent ACTIVE_LIVE/ACTIVE_DEAD distinction, lazy TPIDR2 save buffer, exception-handler state, inline asm ZA/ZT0 modeling, and PSTATE.SM call switching must agree with ABI semantics. The code explicitly emits `sorry` for nonlocal gotos or catching non-call exceptions in unsupported SME cases.

Memory tagging expansion assumes size alignment to 16-byte granules and depends on address predicates for unrolled stores. Incorrect offset range checks or loop setup could produce invalid `STG/ST2G` addressing or under-tag memory.

SLS thunk emission depends on section switching and CFI boundaries. The function-thunk path saves/restores the current section to avoid mismatched `.cfi_startproc`/`.cfi_endproc`, and shared thunks use conservative barriers so that stubs can be used by any function in the translation unit.

Assembly output helpers often return pointers to static buffers. They are suitable for GCC's template emission style but are not reentrant general-purpose formatting APIs.

Several diagnostic hooks intentionally reject operations on `svbool_t`, GNU/SVE vector mixes, and `mfloat8_t`. These are user-visible language diagnostics, so wording and exact rejection conditions are compatibility-sensitive.

## Unresolved Cross-Chunk References

The line range starts immediately after `aarch64_mask_from_zextract_ops`; its caller context and surrounding immediate predicates are in the previous chunk.

Most predicates and support routines called here are defined earlier in `aarch64.cc`, including vector mode classification, SVE/SME immediate parsing, address classification, ABI attribute interpretation, compare generation, PSTATE.SM primitive switching, and TPIDR2/ZA/ZT0 save-restore helpers.

Generated AArch64 `.md` patterns are outside this source file. Full verification of operand ordering and legality for emitted instructions such as `gen_aarch64_sve_revbhw`, `gen_aarch64_compare_and_swap_lse`, `gen_aarch64_store_exclusive_pair`, MTE `addg/irg/gmi`, and SME mode instructions requires the machine-description files.

The target hook registration table appears after this chunk. This report identifies hook implementations, but the exact macro assignments and which hooks are enabled for this backend are resolved later in the file.

Selftests continue beyond line 33421. This chunk only includes the RTL-loader test and the beginning of `aarch64_test_fractional_cost`; sysreg, SVE folding, JSON tuning tests, and selftest registration are outside the requested range.
