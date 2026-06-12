# Chunk Research: chunk_612dd350a923_0002

Source path: `sources/gcc/gcc/config/loongarch/loongarch.cc`  
Line range: 9368-12517

## Scope

This chunk covers the final part of LASX variable vector permutation expansion, constant vector permutation recognition and lowering, vector extract/reduction/unpack/init helpers, vector compare/conditional lowering, floating reciprocal/sqrt approximation helpers, vector misalignment and mode hooks, function multiversioning support, stack canary address materialization, and the final `targetm` hook table for the LoongArch GCC backend.

The chunk begins in the middle of `loongarch_expand_vec_perm_1`, so its initial local variables and earlier mode cases are defined in the previous chunk. It ends at `struct gcc_target targetm = TARGET_INITIALIZER` and includes `gt-loongarch.h`.

## APIs And Entry Points

Vector permutation APIs:

- `loongarch_expand_vec_perm_1` tail handles LASX byte/halfword variable shuffles by permuting 128-bit halves with `gen_lasx_xvpermi_d`, running `gen_simd_vshuf`, then blending two candidate results with `loongarch_expand_vec_cond_expr` when two input operands are involved.
- `loongarch_is_quad_duplicate`, `loongarch_is_extraction_permutation`, `loongarch_is_lasx_lowpart_interleave`, `loongarch_is_lasx_lowpart_interleave_2`, `loongarch_is_lasx_highpart_interleave`, `loongarch_is_lasx_highpart_interleave_2`, and `loongarch_is_elem_duplicate` classify constant selector patterns for LASX vector permutes.
- `loongarch_expand_vec_perm_const` implements the backend-specific constant vector permutation expansion. It delegates 128-bit vectors to LSX shuffle expansion, tries direct `vec_select`/`vec_concat` expansion, immediate-set shuffles, even/odd shuffles, interleaves, duplicate quads, extraction, and single-element broadcasts.
- `loongarch_vectorize_vec_perm_const` is the `TARGET_VECTORIZE_VEC_PERM_CONST` hook. It normalizes operands into registers, builds `expand_vec_perm_d`, classifies one-vector versus two-vector selectors, performs testing-only sequence generation, and retries with the original two-vector permutation when folding equal operands into one vector failed.

Vector operation APIs:

- `loongarch_cpu_sched_reassociation_width` and `loongarch_sched_reassociation_width` implement `TARGET_SCHED_REASSOCIATION_WIDTH`, returning wider reassociation for supported vector modes and floating operations on known tunes.
- `loongarch_expand_vector_extract` emits extraction from vector registers. LASX `V32QI` and `V16HI` are recursively narrowed to LSX half vectors when the element is in the upper half; generic extraction uses `VEC_SELECT` plus zero/sign extension annotations.
- `emit_reduc_half` shifts or permutes the upper half of a vector down for reduction steps across LSX/LASX integer and floating modes.
- `loongarch_expand_vector_reduc` performs a tree-style reduction by repeatedly generating a shifted half vector and applying the supplied binary RTL pattern.
- `loongarch_expand_vec_unpack` expands signed/unsigned integral vector unpack operations, using LASX high-half swap plus low unpack for 256-bit modes and LSX interleave with sign masks for 128-bit modes.
- `loongarch_lsx_vec_parallel_const_half` builds a `PARALLEL` selector for the low or high half of a vector.
- `loongarch_constant_elt_p`, `loongarch_gen_const_int_vector_shuffle`, `loongarch_expand_vector_group_init`, `loongarch_expand_vector_init_same`, and `loongarch_expand_vector_init` support vector constant and mixed scalar initialization for LSX/LASX modes.
- `loongarch_hard_regno_caller_save_mode` returns a precise caller-save mode when known, otherwise asks `choose_hard_reg_mode`.

Vector compare and conditional APIs:

- `loongarch_expand_lsx_cmp` lowers integer and floating vector comparisons, normalizing unsupported comparison directions, forcing constants into registers when needed, and inverting `NE` through `EQ` plus bitwise NOT.
- `loongarch_expand_vec_cond_expr` expands vector conditionals from a comparison expression into either a direct mask result or bitselect expression over integer vector subregs.
- `loongarch_expand_vec_cond_mask_expr` performs the same select operation when the mask result is already available.
- `loongarch_expand_vec_cmp` is a thin wrapper for integer vector compare expanders.

Scalar, ABI, and math helper APIs:

- `loongarch_promote_function_mode` implements function argument/return promotion, including libcalls with `type == NULL_TREE`.
- `loongarch_starting_frame_offset` returns the outgoing-argument area offset when frames grow upward.
- `loongarch_build_const_vector` and `loongarch_build_signbit_mask` build scalar/vector constants used by floating sign-bit operations.
- `loongarch_emit_swrsqrtsf` emits reciprocal square-root or square-root approximations using estimate instructions plus one Newton-Raphson refinement.
- `loongarch_emit_swdivsf` emits approximate single-precision division using reciprocal estimate plus refinement.
- `loongarch_builtin_support_vector_misalignment` implements the vectorizer misalignment hook, restricting strict-alignment LSX/LASX accesses when no misaligned move optab exists or alignment is unknown.
- `loongarch_gen_stepped_int_parallel` builds stepped integer `PARALLEL` selectors.
- `loongarch_c_mode_for_floating_type`, `loongarch_c_mode_for_suffix`, and `loongarch_bitint_type_info` define long-double, literal suffix, and `_BitInt` mode behavior.
- `loongarch_optab_supported_p` gates `rsqrt_optab` on speed optimization and unsafe finite math.
- `loongarch_asm_code_end` emits verbose assembly comments describing selected CPU/tune/base ISA and selected feature predicates.
- `loongarch_compute_pressure_classes` exposes `GENERAL_REGS`, `FP_REGS`, and `FCC_REGS` to register-pressure computation.

Function multiversioning APIs:

- `loongarch_can_inline_p` rejects unsafe inlining across incompatible target options, ISA evolution bits, SIMD levels, code models, and versioned/non-versioned callers, with an `always_inline` exception after architectural compatibility checks.
- `loongarch_process_target_version_attr` validates and applies `target_version` attributes, accepting `"default"` and parsing feature/priority strings before passing only the option portion to `loongarch_process_target_attr`.
- `loongarch_option_valid_version_attribute_p` saves/restores global target options while validating `target_version`, merges with existing function-specific target options, runs option override, and installs a new target option node on the function decl.
- `loongarch_get_function_versions_dispatcher` creates an IFUNC dispatcher declaration for a version chain, links dispatcher version info to the default chain, and stores the dispatcher resolver on every version.
- `loongarch_mangle_decl_assembler_name` appends `.default` or a sanitized `target_version` suffix to versioned function assembler names.
- `get_suffixed_assembler_name` strips an existing `.default` suffix from a default version assembler name, then appends a requested suffix.
- `get_feature_mask_for_version` extracts the `target_version` feature mask and optional priority vector for a function version.
- `loongarch_check_target_clone_version` validates `target_clones` version strings.
- `add_condition_to_bb`, `dispatch_function_versions`, `make_resolver_func`, and `loongarch_generate_version_dispatcher_body` build the IFUNC resolver function and its GIMPLE basic-block chain.
- `loongarch_option_same_function_versions` compares parsed feature masks for version equivalence.

Assembly and target registration APIs:

- `loongarch_output_asm_load_canary` emits an unsplittable sequence that materializes and optionally loads the stack canary address/value, choosing `la.global`/`la.local` aliases or explicit relocations based on `la_opt_explicit_relocs` and symbol classification.
- Lines 12200-12517 bind a large set of GCC target hooks to LoongArch implementations, including option handling, address legitimacy, scheduling, ABI, vectorization, builtins, reload, shrink wrapping, attributes, ASAN shadow offset, function multiversioning, and final `targetm` initialization.

## Control Flow

The permutation flow first attempts the most direct forms. `loongarch_vectorize_vec_perm_const` reduces the GCC `vec_perm_indices` to a byte selector array, determines whether the selector uses `op0`, `op1`, or both, and folds one-input cases by masking selectors to `nelt - 1`. In testing mode it creates raw pseudo registers and wraps expansion in `start_sequence`/`end_sequence` to prove whether a pattern is supported without emitting code.

`loongarch_expand_vec_perm_const` dispatches 128-bit modes to LSX. For 256-bit LASX modes it tries direct vselect/concat forms, then specialized recognizers. Some recognized patterns immediately emit their own instruction sequences; quad duplicate and extraction remap selectors into a constant integer vector and fall through to `gen_simd_vshuf`; single-element duplicate uses `xvpermi.q` to place the desired 128-bit lane into both halves before `xvrepl128vei.*`.

Vector initialization first inspects all elements, high half, low half, and whether both halves match. For LASX 256-bit modes it may initialize only one half and mirror/merge it, or initialize high and low halves separately and combine them with a LASX merge/permutation. For LSX modes it either broadcasts, builds two floating elements at once with `vilvl`, mirrors matching halves, or inserts differing elements. Without LSX/LASX it only handles all-constant vectors and two-element concatenations.

Vector conditionals are lowered through integer masks. `loongarch_expand_vec_cond_expr` emits the comparison with `loongarch_expand_lsx_cmp`, handles the exact mask-producing case `? -1 : 0`, otherwise converts floating vector operands through integer subregs as needed and emits `(not mask & src2) | (mask & src1)`.

The approximate math helpers emit straight-line RTL. `loongarch_emit_swrsqrtsf` builds constants 0.5 and 1.5, selects scalar or vector estimate UNSPEC codes, optionally masks out the estimate for `sqrt(0.0)`, then emits multiply/FMA refinement. `loongarch_emit_swdivsf` builds 2.0, emits a reciprocal estimate for the divisor, refines it with FMA, and multiplies either by `a` or directly by the reciprocal path when `a` is 1.

Function multiversioning control flow starts with attribute validation on each version, then `loongarch_get_function_versions_dispatcher` finds the default version at the head of the cgraph version chain and creates an IFUNC dispatcher if the target supports IFUNC. `loongarch_generate_version_dispatcher_body` creates the resolver function, gathers all version decls, calls `dispatch_function_versions`, rebuilds cgraph edges, and repairs assembler names. The resolver calls `__init_loongarch_features_resolver`, reads `__loongarch_feature_bits.features`, bitwise-inverts the mask, and appends a reverse-order chain of tests. Each non-default condition returns the address of a version when `(mask_var & feature_mask) == 0`; the default version simply returns its address.

The final target hook block is preprocessor-driven control flow: each `#undef`/`#define` replaces a generic GCC target hook with the LoongArch implementation that earlier chunks or this chunk define. `TARGET_INITIALIZER` then consumes these macros to instantiate `targetm`.

## State And Side Effects

RTL emission side effects dominate the vector and math sections. Helpers allocate pseudos with `gen_reg_rtx`, force operands into registers, emit moves, emit target-specific generated insns, build `CONST_VECTOR` or `PARALLEL` RTX nodes, and use `gcc_unreachable` for unsupported modes.

`loongarch_vectorize_vec_perm_const` mutates the local `expand_vec_perm_d` state: `target`, `op0`, `op1`, `perm`, `nelt`, `one_vector_p`, and `testing_p`. It also may temporarily build and discard an RTL sequence in testing mode.

Vector initialization tracks per-element state in fixed arrays `val[32]`, `val_hi[32]`, and `val_lo[16]`; it computes `nvar`, `hi_nvar`, `lo_nvar`, `all_same`, `hi_same`, `lo_same`, and `half_same` to choose the shortest expansion sequence.

Comparison and conditional expansion depend on the exact RTL constant identities `CONSTM1_RTX` and `CONST0_RTX` in particular modes. They create temporary integer-vector registers and may reinterpret floating vector operands through `simplify_gen_subreg`.

Function attribute validation intentionally mutates global target option state while processing one function. `loongarch_option_valid_version_attribute_p` saves `global_options`/`global_options_set`, restores existing function options or current options, calls option override, builds a target option node, assigns `DECL_FUNCTION_SPECIFIC_TARGET`, and then restores the saved global options.

Function multiversioning mutates GCC tree and cgraph state: it creates dispatcher/resolver `FUNCTION_DECL`s, sets `dispatcher_function`, `definition`, `dispatcher_resolver`, IFUNC attributes, COMDAT/visibility bits, aliases, lowered basic blocks, GIMPLE statements, edges, and assembler names in `symtab`.

`loongarch_output_asm_load_canary` directly emits assembly strings to the output stream through `output_asm_insn`. `loongarch_asm_code_end` writes verbose comments and trailing newlines to `asm_out_file`.

The hook table mutates compilation by binding global `targetm` behavior. Although implemented as macros, the side effect is broad: subsequent GCC target callbacks dispatch into functions from this and earlier chunks.

## Dependencies

This chunk depends on earlier LoongArch backend definitions in the same file:

- `struct expand_vec_perm_d`, `loongarch_expand_lsx_shuffle`, `loongarch_expand_vselect_vconcat`, `loongarch_is_imm_set_shuffle`, `loongarch_expand_vec_perm_even_odd`, `loongarch_expand_vec_perm_interleave`, and earlier cases of `loongarch_expand_vec_perm_1`.
- ISA/tuning globals and predicates such as `la_target`, `ISA_HAS_LSX`, `ISA_HAS_LASX`, `ISA_HAS_FRECIPE`, `TARGET_32BIT`, `STRICT_ALIGNMENT`, `LSX_SUPPORTED_MODE_P`, and `LASX_SUPPORTED_MODE_P`.
- LoongArch helper APIs including `loongarch_emit_move`, `loongarch_emit_binary`, `loongarch_const_vector_same_int_p`, `loongarch_signed_immediate_p`, `loongarch_classify_symbol`, `ssp_operand`, `ssp_normal_operand`, and many target hooks defined before this chunk.
- Function multiversioning parsers and comparators declared outside this chunk, especially `loongarch_parse_fmv_features`, `loongarch_compare_version_priority`, `make_dispatcher_decl`, and `is_function_default_version`.

It also depends on generated machine-description interfaces:

- LASX and LSX pattern emitters such as `gen_lasx_xvpermi_d`, `gen_simd_vshuf`, `gen_lasx_xvrepl128vei_*`, `gen_lsx_vbsrl_*`, `gen_vec_unpack*_lo_*`, `gen_vec_set*`, `gen_lasx_vecinit_merge_*`, `gen_lsx_vreplgr2vr_*`, `gen_lasx_xvreplgr2vr_*`, and many others.
- Optabs and generated insn availability such as `movmisalign_optab` and `CODE_FOR_nothing`.

Generic GCC dependencies include RTL builders and emitters (`rtx`, `machine_mode`, `emit_insn`, `emit_move_insn`, `gen_rtx_*`, `force_reg`, `gen_lowpart`, `simplify_gen_subreg`), tree and GIMPLE builders (`tree`, `build_decl`, `build_function_type_list`, `gimple_build_assign`, `gimple_build_cond`, `split_block`, `make_edge`), cgraph/symtab APIs, target hook macros, diagnostic helpers (`error_at`, `sorry`), math flags (`flag_finite_math_only`, `flag_trapping_math`, `flag_unsafe_math_optimizations`), and wide-int/REAL_VALUE helpers.

## Risks And Edge Cases

- `loongarch_is_extraction_permutation` contains `if (buf != 0 || buf != d->nelt) return false;`. Since `buf` cannot be both `0` and `d->nelt` for normal nonzero vector lengths, this condition appears to reject every selector. The likely intended logic may have been "neither 0 nor nelt"; this should be verified against adjacent chunks/tests before changing.
- `get_feature_mask_for_version` sets `feature_mask = 0ULL` for a default version instead of `*feature_mask = 0ULL`. Because callers often initialize the local mask to zero first, this may be harmless today, but it is a visible pointer-assignment bug risk if reused with a nonzero pointed value.
- The chunk starts mid-function, so correctness of the opening `t1`/`t2` blend path depends on earlier selector clamping, mode normalization, and switch cases outside the chunk.
- LASX permutation semantics are lane-restricted to 128-bit halves. The code has multiple selector remapping paths to emulate GCC's full 512-bit conceptual concat semantics; off-by-half errors can silently generate wrong vector code.
- `loongarch_expand_vec_perm_const` uses `unsigned char` selectors and `MAX_VECT_LEN`; changes to supported vector lengths or element counts could overflow selector storage or fixed local arrays.
- `loongarch_expand_vector_init` has several mode-specific function-pointer tables with intentional fallthrough from LASX to LSX cases. Missing a function pointer for a new mode will surface as null calls or unreachable paths.
- Floating vector initialization handles the first two elements specially using interleave instructions and starts insertion after `i > 1`; duplicate element comparisons must remain aligned with that convention.
- Vector conditional lowering assumes constants have mode-compatible `CONST0_RTX`/`CONSTM1_RTX` forms and uses integer subregs for floating vectors. Mode mismatches here can cause invalid RTL.
- Approximate division/sqrt helpers are only safe under the math flags accepted by `use_rsqrt_p` and related pattern predicates. They explicitly trade IEEE edge-case behavior for speed.
- Function multiversioning resolver generation manipulates lowered CFG manually. Incorrect edge flags, missing `gimple_set_bb`, or wrong reverse-order priority can produce invalid GIMPLE or dispatch the wrong version.
- The resolver tests an inverted feature mask and branches on equality to zero. This is subtle: feature mask semantics from `loongarch_parse_fmv_features` must stay consistent with `__loongarch_feature_bits.features`.
- The `target_version` option processing temporarily restores and overwrites global options. Early returns or future edits could leak target state across function declarations.
- `loongarch_output_asm_load_canary` notes that the assembly cannot be split for security. Any scheduler-visible rewrite or pattern split around this sequence could weaken stack protector assumptions.
- The final hook table is high blast radius. A wrong macro binding can redirect generic GCC behavior for all LoongArch compilation, not just the local feature being edited.

## Unresolved Cross-Chunk References

- Earlier chunk context is needed for the full `loongarch_expand_vec_perm_1` control flow, including initial mode cases and selector clamping before line 9368.
- Earlier vector permutation helpers define the behavior of `loongarch_expand_lsx_shuffle`, direct `vec_select`/`vec_concat` expansion, immediate-set shuffles, even/odd shuffles, and interleave expansion.
- Many hooks registered at the end are implemented before this chunk: option override/save/restore, address legitimacy, scheduling, ABI argument handling, builtins, reload, shrink wrapping, ASAN, attributes, and cost modeling.
- Generated pattern functions come from LoongArch `.md` files, not this source file; their operand constraints and exact instruction semantics must be checked there for instruction-level changes.
- Function multiversioning feature parsing and priority comparison are declared in `loongarch-protos.h` and referenced here but not defined in this chunk. The parser's mask/priority contract is required to validate resolver ordering and `target_clones` behavior.
- Runtime symbols `__init_loongarch_features_resolver` and `__loongarch_feature_bits` are assumed to exist with hidden visibility and a `features` field layout compatible with the generated resolver.
