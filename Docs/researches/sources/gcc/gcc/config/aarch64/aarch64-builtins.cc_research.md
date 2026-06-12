# Research: sources/gcc/gcc/config/aarch64/aarch64-builtins.cc

## Purpose
This file is the main AArch64 builtin implementation unit for GCC's general ACLE and AdvSIMD support. It defines builtin type metadata, registers builtin declarations, validates target-feature requirements and immediate arguments, expands frontend builtin calls into RTL patterns, and performs tree/GIMPLE folding for cases that can be lowered to simpler IR.

## Important APIs/Data Structures
- `aarch64_builtin_decls[]`: central table mapping AArch64 builtin subcodes to `FUNCTION_DECL`s used by parsing, folding, and expansion.
- `aarch64_simd_builtin_datum`, `aarch64_crc_builtin_datum`, `aarch64_fcmla_laneq_builtin_datum`, `aarch64_pragma_builtins_data`: table-driven descriptions of builtin names, modes, instruction codes, qualifiers, required extensions, and side-effect flags.
- `aarch64_simd_types[]` and `aarch64_simd_types_trees[]`: static type catalog plus GC-managed tree nodes for internal/user-visible AdvSIMD types.
- `aarch64_target_switcher`: RAII helper that temporarily enables ISA feature bits and register availability while synthetic pragma/header builtins are being declared.
- Type helpers such as `aarch64_simd_builtin_type`, `aarch64_int_or_fp_type`, and `aarch64_lookup_simd_type_in_table` bridge machine modes and qualifier flags to GCC `tree` types.
- Attribute/side-effect helpers such as `aarch64_call_properties`, `aarch64_modifies_global_state_p`, `aarch64_reads_global_state_p`, `aarch64_could_trap_p`, and `aarch64_get_attributes` derive `const`/`pure`/`nothrow`/`leaf` attributes from builtin metadata.
- Validation helpers such as `aarch64_check_required_extensions`, `aarch64_general_required_extensions`, and `aarch64_pragma_builtins_checker` enforce ISA availability, streaming-mode constraints, `-mgeneral-regs-only` restrictions, string-literal requirements for system-register builtins, and lane/immediate bounds.
- Expansion entry points include `aarch64_simd_expand_builtin`, `aarch64_crc32_expand_builtin`, `aarch64_expand_builtin_rsqrt`, `aarch64_expand_fcmla_builtin`, `aarch64_expand_builtin_tme`, `aarch64_expand_builtin_ls64`, `aarch64_expand_builtin_memtag`, `aarch64_expand_builtin_data_intrinsic`, `aarch64_expand_pragma_builtin`, and FPSR/FPCR/GCS helpers.
- Folding entry points include `aarch64_general_fold_builtin`, `aarch64_general_gimple_fold_builtin`, `aarch64_gimple_fold_pragma_builtin`, `aarch64_fold_load`, `aarch64_fold_store`, `aarch64_fold_permute`, and `aarch64_fold_lo_call_to_hi`.

## Control Flow
Initialization starts by creating scalar extension types (`__mfp8`, `__fp16`, `__bf16`) and AdvSIMD vector types, then registering builtin declarations for SIMD, CRC32, rsqrt, TME, RNG, system-register, memtag, LS64, prefetch, GCS, PCDPHINT, and pragma-driven ACLE intrinsics. `handle_arm_neon_h` and `handle_arm_acle_h` synthesize builtin availability for pragma-emulated header inclusion, using `aarch64_target_switcher` to force the necessary ISA state.

Call checking flows through `aarch64_general_check_builtin_call`. It first derives required ISA bits from builtin code, rejects unavailable extensions or missing register classes, and then applies per-family argument checks. Pragmatic intrinsics use `aarch64_pragma_builtins_checker`, while special families like `RSR/WSR` enforce string-literal operands directly.

Lowering splits by phase. Tree folding rewrites simple builtins to generic expressions such as `ABS_EXPR`, `FLOAT_EXPR`, `VIEW_CONVERT_EXPR`, and lane-check elision. GIMPLE folding replaces many vector builtins with direct loads/stores, permutes, reductions, saturation internal functions, and high-part variants when that avoids extra subvector moves. If folding does not handle the builtin, RTL expansion dispatches to instruction-specific emitters, validates immediate operands again where necessary, and emits target patterns via `GEN_FCN`, `expand_insn`, or explicit helper logic.

## Dependencies
- GCC middle-end and frontend infrastructure: `tree`, `gimple`, SSA, folding helpers, target hooks, `add_builtin_function`, `simulate_builtin_function_decl`, and `lang_hooks`.
- AArch64 backend tables and macros from generated `.def` files such as `aarch64-simd-builtin-types.def`, `aarch64-simd-pragma-builtins.def`, `aarch64-builtin-pairs.def`, and `aarch64-option-extensions.def`.
- Machine-description artifacts such as `enum insn_code`, `insn_data[]`, `GEN_FCN`, `UNSPEC_*` values, and register-mode predicates.
- Backend globals including ISA flags, endianness helpers, target options, and `cfun->machine` state used to track vector loads and current properties.

## Integration Points
- `aarch64-c.cc` delegates overloaded builtin resolution and call validation into this file via `aarch64_resolve_overloaded_builtin_general` and `aarch64_general_check_builtin_call`.
- Header-emulation pragmas depend on `handle_arm_neon_h` and `handle_arm_acle_h` to materialize the same builtin surface that ACLE headers expect.
- Generic GCC optimization passes consume the fold results produced here, especially the GIMPLE rewrites to internal functions, `MEM_REF`, `VEC_PERM_EXPR`, and `BIT_FIELD_REF`.
- Later RTL expansion and instruction selection depend on the exact machine modes, `insn_code`s, and attribute flags encoded in this file's tables.

## Risks
- The file is heavily table-driven; mismatches between builtin subcodes, `.def` entries, and `aarch64_builtin_decls[]` indexing can silently route calls to the wrong declaration or expansion path.
- Lane handling is endian-sensitive and duplicated across validation, folding, and RTL expansion; off-by-one or endian conversion mistakes would produce valid-looking but incorrect vector element selection.
- `aarch64_target_switcher` deliberately changes backend-global state without a full target switch. That keeps builtin synthesis cheap, but it also means any overlooked state dependency can create subtle header/pragma inconsistencies.
- Some checks intentionally suppress duplicate diagnostics (`reported_missing_extension_p`, `reported_missing_registers_p`), which reduces noise but can hide the breadth of failures in one compile.
- Overloaded memtag and `stshh` resolution mutates `TREE_TYPE` based on operands. If operand types are unexpected or incomplete, later diagnostics can become harder to interpret.

## Test/Build Signals
- The file compiles only when generated AArch64 machine-description metadata and builtin `.def` tables are in sync; build breaks here usually indicate backend table skew.
- Good regression signals include ACLE header tests, pragma-emulation tests for `arm_neon.h`/`arm_acle.h`, target-feature gating tests, lane-immediate diagnostic tests, and GIMPLE/RTL scan tests for folded loads, permutes, reductions, and special builtins like memtag, LS64, TME, and RNG.
- LTO is a notable signal path because `handle_arm_neon_h` is invoked during builtin setup when `in_lto_p`, and the file contains explicit comments about keeping pragma-defined types/functions available internally during LTO.
