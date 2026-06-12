# Research: sources/gcc/gcc/config/aarch64/aarch64-c.cc

## Purpose
This file implements AArch64-specific C-family frontend hooks. Its main jobs are to publish preprocessor builtins/macros that reflect the active target configuration, react to `#pragma GCC target` state changes, expose `#pragma GCC aarch64` header-emulation hooks, and route overloaded builtin resolution and builtin-call validation into the backend builtin machinery.

## Important APIs/Data Structures
- `aarch64_def_or_undef`: small helper for conditionally defining or undefining preprocessor macros.
- `aarch64_define_unconditional_macros`: emits AArch64 macros that are always expected once the target is AArch64, including architecture identity, alignment maxima, basic ACLE feature flags, and macroized Arm keyword attributes.
- `aarch64_update_cpp_builtins`: recomputes all target-dependent macros from current backend state, including endianness, floating-point, crypto, SVE/SME, memtag, PAC/BTI/GCS, FP8, LS64, RCPC, and function multi-versioning indicators.
- `aarch64_cpu_cpp_builtins`: `TARGET_CPU_CPP_BUILTINS` hook entry point that performs unconditional setup followed by target-state-specific updates.
- `aarch64_pragma_target_parse`: target pragma parser hook that applies or restores target options, rebuilds current target-option nodes, resets previous function declarations, refreshes predefined macros, and refreshes target globals when popping state.
- `aarch64_pragma_aarch64`: dispatches pragma strings such as `"arm_sve.h"`, `"arm_sme.h"`, `"arm_neon.h"`, `"arm_acle.h"`, and `"arm_neon_sve_bridge.h"` into the corresponding header-emulation handlers.
- `aarch64_resolve_overloaded_builtin` and `aarch64_check_builtin_call`: target hooks that classify builtin calls by AArch64 builtin class and delegate to general or SVE-specific handlers.
- `aarch64_register_pragmas`: registers the pragma parser and builtin hooks with `targetm` and the C frontend.

## Control Flow
During frontend startup, `aarch64_cpu_cpp_builtins` defines the fixed AArch64 macro baseline and then derives dynamic macros from the current target state. That dynamic path is intentionally reusable because `#pragma GCC target` can change backend options mid-translation unit.

When a target pragma is parsed, `aarch64_pragma_target_parse` either applies new target attributes or restores a saved option node, rebuilds the current target option node, resets cached backend declaration state, temporarily suppresses `-Wunused-macros` noise, and re-runs `aarch64_update_cpp_builtins` so the preprocessor view matches the backend view. If the operation is a pop/reset, it also calls `aarch64_save_restore_target_globals` so optab predicates and related cached target globals stay coherent.

Builtin-call handling has a second dispatch role. `aarch64_resolve_overloaded_builtin` examines the builtin-class bits encoded in `DECL_MD_FUNCTION_CODE`, then forwards general builtins to `aarch64_resolve_overloaded_builtin_general` and SVE builtins to `aarch64_sve::resolve_overloaded_builtin`. `aarch64_check_builtin_call` repeats the same split for call validation.

## Dependencies
- GCC C-family frontend and preprocessor interfaces: `cpp_reader`, `cpp_define`, `cpp_undef`, pragma parsing, and builtin registration hooks.
- AArch64 backend globals and option/state helpers such as `aarch64_process_target_attr`, `aarch64_override_options_internal`, `aarch64_save_restore_target_globals`, `aarch64_reset_previous_fndecl`, and ISA feature predicates/macros.
- Backend builtin implementations in `aarch64-builtins.cc` and SVE-specific code in the `aarch64_sve` namespace.

## Integration Points
- Macro definitions here are the frontend contract seen by ACLE headers and user source; they must match the actual instruction availability enforced later by builtin validation and code generation.
- `#pragma GCC aarch64` is the frontend entry into synthetic header support implemented mostly in `aarch64-builtins.cc` and SVE support files.
- Overloaded builtin resolution/checking connects frontend parsing to the backend builtin declaration tables and target-feature diagnostics.

## Risks
- `aarch64_update_cpp_builtins` mirrors a large amount of backend state in macro form. Any feature added to code generation but omitted here creates frontend/backend drift that can break headers or conditional compilation.
- The pragma path mutates global target state mid-translation unit. Missing a cache refresh or restore step would leave preprocessor macros, optabs, and backend option nodes inconsistent.
- Macroized Arm keyword attributes temporarily relax preprocessor warnings for variadic macros. If those warning flags are not restored correctly, unrelated preprocessing diagnostics could change after pragma handling.
- The overloaded builtin dispatcher only handles known builtin classes. New classes require synchronized updates here and in the builtin encoding scheme.

## Test/Build Signals
- Preprocessor tests that scan predefined macros under different `-march`, `-mcpu`, endianness, ABI, SVE/SME, memtag, and PAC/BTI/GCS configurations are the strongest signal for this file.
- Pragma tests should confirm that `#pragma GCC target` changes both code-generation behavior and predefined macro sets, and that `#pragma GCC aarch64 "..."` recognizes supported pseudo-headers and rejects unknown ones.
- Any failures in overloaded builtin diagnostics or ACLE header inclusion often trace through the hooks installed here.
