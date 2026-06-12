# Research: sources/gcc/gcc/config/loongarch/loongarch-c.cc

## Purpose
This file provides LoongArch-specific C-family frontend hooks. Its main job is to define and refresh preprocessor builtins/macros that describe the selected LoongArch ISA, ABI, tuning model, SIMD availability, and ISA-evolution features, including updates caused by `#pragma GCC target`.

## Important APIs/data structures
- `loongarch_define_unconditional_macros(cpp_reader*)`: emits base architecture, ABI width, `_Float128`, and native data-size macros that do not depend on later option mutation.
- `loongarch_update_cpp_builtins(cpp_reader*)`: refreshes macros derived from `la_target`, FPU ABI, SIMD state, and evolution features.
- `loongarch_cpu_cpp_builtins(cpp_reader*)`: public entry that asserts the machine identity and applies both unconditional and target-sensitive macros.
- `loongarch_pragma_target_parse(tree args, tree pop_target)`: hook for validating and applying `#pragma GCC target`.
- `loongarch_register_pragmas()`: installs the pragma parser through `targetm.target_option.pragma_parse`.
- `la_target`: shared LoongArch target configuration object consumed for macro values.

## Control flow
Normal preprocessing enters through `loongarch_cpu_cpp_builtins()`, which emits generic LoongArch assertions, calls `loongarch_define_unconditional_macros()`, and then calls `loongarch_update_cpp_builtins()`. The update step first undefines mutable macros, then repopulates them from `la_target`, covering `__loongarch_arch`, `__loongarch_tune`, float ABI markers, `__loongarch_frlen`, LSX/LASX flags, SIMD width, and all evolution feature macros listed in `la_evo_*` arrays. It also computes the minimum ISA version macro pair by scanning enabled evolution features.

For pragma handling, `loongarch_pragma_target_parse()` either processes a new attribute list via `loongarch_process_target_attr()` and `loongarch_option_override_internal()`, or restores a previous target option state with `cl_target_option_restore()`. It rebuilds `target_option_current_node`, resets cached function-declaration state with `loongarch_reset_previous_fndecl()`, temporarily suppresses `-Wunused-macros`, forces builtin token locations, and reruns `loongarch_update_cpp_builtins()` so the preprocessor sees the new option state. On pop/reset paths it also calls `loongarch_save_restore_target_globals()` to refresh global predicates such as optab availability.

## Dependencies
- C-family preprocessing infrastructure from `cpplib.h`, `c-family/c-common.h`, and `c-family/c-pragma.h`.
- Global target option machinery from `target.h`, `tm.h`, `tm_p.h`, and option-node helpers like `build_target_option_node`.
- LoongArch option and target-state helpers defined elsewhere, including `la_target`, `loongarch_process_target_attr`, `loongarch_option_override_internal`, `loongarch_reset_previous_fndecl`, and `loongarch_save_restore_target_globals`.
- ISA evolution metadata from `loongarch-evolution.h` and string arrays from LoongArch definition modules.

## Integration points
- Implements the target’s `TARGET_CPU_CPP_BUILTINS` behavior for C-family frontends.
- Connects `#pragma GCC target` to LoongArch option parsing and preprocessor macro refresh.
- Consumes architecture and tuning strings from the shared LoongArch property tables so driver normalization, backend options, and preprocessor macros stay consistent.
- Uses ISA-evolution feature metadata so newly added features automatically surface as macros when the bitmask arrays are updated.

## Risks
- Macro updates are stateful and rely on first undefining mutable macros; missing an undef or define path would leave stale state after pragma changes.
- ISA-version computation is hand-rolled and has a special-case suppression for LASX on version 1.1-or-earlier combinations; that policy can drift from architecture documentation.
- The `FRECIPE` macro is gated on both feature bit and hard-float ABI, unlike other evolution features. That asymmetry is intentional here but easy to miss in future changes.
- Correctness depends on option-global refresh after pragma pop/reset. If external helpers do not recompute all derived state, preprocessor macros and backend availability predicates can diverge.

## Test/build signals
- The file uses `cpp_force_token_locations` and `warn_unused_macros` suppression, which implies frontend tests likely check both macro presence and absence without spurious warnings.
- Successful integration requires `#pragma GCC target` tests to observe macro transitions when pushing and popping target options.
- Build-time failures would likely surface as missing helper declarations or stale target-hook wiring rather than local compilation issues, since this file is mostly glue code.
