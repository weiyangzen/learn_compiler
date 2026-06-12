# Research: sources/gcc/gcc/config/arm/arm-builtins.cc

## Purpose
`arm-builtins.cc` is the main implementation file for ARM backend builtins. It defines builtin metadata tables, internal scalar and vector types, registration logic for ACLE/NEON/VFP/CDE/MVE/Crypto builtins, RTL expansion paths, target gating, several validation hooks, and a small GIMPLE folding optimization.

## Important APIs/data structures
- The core descriptor types are `arm_builtin_datum` and `arm_builtin_cde_datum`.
- Builtin inventories are stored in `vfp_builtin_data[]`, `neon_builtin_data[]`, `mve_builtin_data[]`, `acle_builtin_data[]`, and `cde_builtin_data[]`, populated from `.def` files.
- `enum arm_builtins` defines the backend-wide builtin ID space and base offsets such as `ARM_BUILTIN_VFP_BASE`, `ARM_BUILTIN_NEON_BASE`, `ARM_BUILTIN_ACLE_BASE`, `ARM_BUILTIN_CDE_BASE`, and `ARM_BUILTIN_MVE_BASE`.
- Registered declarations are cached in `static GTY(()) tree arm_builtin_decls[ARM_BUILTIN_MAX]`.
- SIMD type support uses `arm_scalar_builtin_types[]`, `arm_simd_types[]`, `arm_fp16_type_node`, `arm_bf16_type_node`, and several internal vector/scalar type nodes.
- Type construction helpers include `arm_mangle_builtin_type`, `arm_simd_builtin_std_type`, `arm_lookup_simd_builtin_type`, `arm_simd_builtin_type`, `arm_init_simd_builtin_types`, and `arm_init_simd_builtin_scalar_types`.
- Registration helpers include `arm_general_add_builtin_function`, `arm_init_builtin`, `arm_init_acle_builtins`, `arm_init_cde_builtins`, `arm_init_mve_builtins`, `arm_init_neon_builtins`, `arm_init_vfp_builtins`, `arm_init_crypto_builtins`, and `arm_init_builtins`.
- Expansion helpers include `arm_expand_unop_builtin`, `arm_expand_binop_builtin`, `arm_expand_ternop_builtin`, `arm_general_expand_builtin_args`, `arm_general_expand_builtin_1`, `arm_expand_acle_builtin`, `arm_expand_neon_builtin`, `arm_expand_vfp_builtin`, `arm_expand_mve_builtin`, `arm_general_expand_builtin`, and `arm_expand_builtin`.
- Additional integration hooks include `arm_check_builtin_call`, `arm_atomic_assign_expand_fenv`, `arm_describe_resolver`, `arm_cde_end_args`, and `arm_general_gimple_fold_builtin`.

## Control flow
- Initialization starts with FP16/BF16 type setup, then conditionally registers SIMD, MVE, NEON, VFP, Crypto, CDE, ACLE, FPSCR, and CMSE builtins based on target features.
- For each builtin, `arm_init_builtin` derives a frontend function type from machine-description operand modes plus qualifier arrays, builds a mangled builtin name when needed, and stores the resulting declaration in `arm_builtin_decls`.
- Expansion dispatch first classifies the builtin namespace by encoded class bits, then routes to MVE-specific logic or general ARM logic.
- General expansion chooses specialized paths for simple unary/binary/ternary builtin families or uses table-driven `arm_general_expand_builtin_args` for descriptor-backed builtins.
- `arm_general_expand_builtin_args` converts tree arguments to RTL, performs pointer-to-memory rewriting for NEON/MVE loads and stores, validates immediates and lane indices, emits the candidate pattern in a temporary sequence, checks `recog_memoized` to ensure the current target supports it, then emits the instruction for real.
- Some builtins are semantic helpers rather than code generators, such as lane-range checks or saturation-immediate checks that diagnose and return `const0_rtx`.
- The file also supplies post-registration and optimization hooks: it marks functions that read the Q or GE bits, rewrites floating-environment save/restore sequences, and folds a specific AES idiom in GIMPLE.

## Dependencies
- Depends heavily on GCC tree, RTL, machine-description, and target-hook infrastructure.
- Pulls builtin inventories from `arm_vfp_builtins.def`, `arm_neon_builtins.def`, `arm_mve_builtins.def`, `arm_acle_builtins.def`, `arm_cde_builtins.def`, `arm-simd-builtin-types.def`, and `crypto.def`.
- Depends on many target predicates and state flags such as `TARGET_MAYBE_HARD_FLOAT`, `TARGET_NEON`, `TARGET_HAVE_MVE`, `TARGET_CDE`, `TARGET_CRYPTO`, and `use_cmse`.
- Integrates with the separate `arm_mve` namespace for MVE declarations, expansion, checks, and header handling.

## Integration points
- This file is the bridge between frontend builtin names and backend machine-description patterns for ARM.
- It synchronizes builtin naming, type identity, and ABI-visible vector types with the Arm C language headers and intrinsic interfaces.
- It uses machine-description operand metadata (`insn_data`) as the source of truth for operand modes and predicates, reducing duplication between builtin typing and actual instruction expansion.
- The `GTY` declaration array means the file participates in GCC's garbage-collected tree infrastructure.

## Risks
- The file is large and table-driven, so descriptor drift is a major risk: qualifier arrays, builtin IDs, `.def` files, and machine-description operands must all stay aligned.
- Feature gating occurs both at registration time and expansion time; inconsistencies can create builtins that exist but always fail, or missing builtins that headers expect.
- The immediate and lane validation logic is subtle, especially for CDE and NEON structure-lane builtins.
- The file uses temporary emission sequences and `recog_memoized` as a support check; target pattern changes can break builtins without any direct source-level change here.

## Test/build signals
- Successful compilation depends on every referenced `.def` inventory, type node, insn code, and MVE helper remaining consistent.
- Strong tests should cover builtin declaration presence, target-feature diagnostics, type mangling for overloaded SIMD forms, immediate and lane validation, NEON/MVE memory access lowering, FPSCR helpers, CMSE helpers, and representative RTL/codegen for ACLE, NEON, VFP, Crypto, CDE, and MVE intrinsics.
