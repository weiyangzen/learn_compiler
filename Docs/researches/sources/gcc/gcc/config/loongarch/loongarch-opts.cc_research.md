# Research: sources/gcc/gcc/config/loongarch/loongarch-opts.cc

## Purpose

This implementation file is the LoongArch target's central option resolver. It converts partially specified `-m...` settings, configure-time defaults, multilib constraints, and derived ISA requirements into one normalized `loongarch_target` instance (`la_target`) plus matching GCC option fields. It also selects cost tables and fills in secondary options such as cache parameters, alignment defaults, relocation mode, and reciprocal-math policy.

## Important APIs and Data Structures

- `struct loongarch_target la_target` is the global resolved target state used by the rest of the backend.
- `const struct loongarch_rtx_cost_data *loongarch_cost` points at the active tuning cost table chosen after option resolution.
- `abi_priority_list[]` and `enabled_abi_types[][]` encode ABI fallback order and the set of configure-time-enabled multilib ABIs.
- `loongarch_init_target(...)` loads raw arch/tune/FPU/SIMD/ABI/cmodel/TLS/evolution fields into a `loongarch_target`.
- `loongarch_config_target(...)` is the main normalization routine. It applies defaults, handles `-msoft-float` / `-msingle-float` / `-mdouble-float`, `-mlsx` / `-mlasx`, ABI fallback, `-march=native`, `-march=abi-default`, code model filtering, and TLS defaults.
- Helper predicates and mappers such as `isa_default_abi`, `isa_base_compat_p`, `isa_fpu_compat_p`, `abi_compat_p`, `abi_default_cpu_arch`, and `default_tune_for_arch` encode compatibility policy.
- Formatting helpers `abi_str`, `isa_str`, `arch_str`, and `multilib_enabled_abi_list` construct diagnostic strings with an obstack.
- `loongarch_update_gcc_opt_status(...)` copies resolved target fields back into `gcc_options` for `--help=target -Q` and later passes.
- `loongarch_parse_mrecip_scheme(...)` and `loongarch_generate_mrecip_scheme(...)` translate between textual `-mrecip=` forms and the bitmask representation.
- `loongarch_target_option_override(...)` applies tuning-dependent side effects after `la_target` is resolved, including alignments, cache params, LA664 defaults, branch cost, strict alignment on LA32, and cmodel/PLT compatibility.
- `loongarch_init_misc_options(...)` initializes non-`la_target` settings such as PIC/G switch interaction, default target flags, explicit relocations, software prefetch, direct-extern-access restrictions, and stack-clash probe parameters.

## Control Flow

1. `loongarch_init_target` stores raw caller-provided values into a target struct without validation.
2. `loongarch_config_target` initializes multilib availability state and diagnostic string storage, then marks which incoming fields were explicitly constrained.
3. ABI selection runs first because `-m*-float` may implicitly force a different floating-point ABI base.
4. CPU selection follows, using `DEFAULT_CPU_ARCH`, `DEFAULT_CPU_TUNE`, tune-from-arch fallback, and special handling for `-march=native` and `-march=abi-default`.
5. ISA construction starts from the default ISA of the resolved arch, then layers explicit FPU/SIMD overrides, legacy `-mlsx` / `-mlasx` flags, and ISA evolution bit updates.
6. Compatibility checks reconcile ISA against ABI. If possible, the code falls back by changing unconstrained `-march`, relaxing unconstrained ABI base, or raising FPU capability; otherwise it emits a fatal error.
7. When `follow_multilib_list_p` is set, ABI fallback is further constrained to configure-time-enabled multilibs, with warnings if no enabled ABI exactly fits.
8. Code model and TLS dialect are finalized, unsupported cmodels are downgraded with warnings, and LA32 disables explicit relocations.
9. `loongarch_target_option_override` then mirrors the resolved target into `gcc_options` and applies tuning-dependent defaults that depend on arch/tune/cmodel.
10. `loongarch_init_misc_options` finishes backend-specific option cleanup for flags that are not represented directly in `loongarch_target`.

## Dependencies

- GCC core infrastructure: `config.h`, `system.h`, `coretypes.h`, `tm.h`, `opts.h`, `diagnostic-core.h`, `obstack.h`.
- LoongArch target metadata from `loongarch-cpu.h`, `loongarch-def.h`, `loongarch-opts.h`, and generated string tables in `loongarch-str.h`.
- Configure-time macros such as `DEFAULT_ABI_BASE`, `DEFAULT_CPU_ARCH`, `DEFAULT_ISA_EXT_FPU`, `TM_MULTILIB_LIST`, `TARGET_DEFAULT_CMODEL`, and assembler capability macros from headers included transitively through the target configuration.
- Global target data arrays such as `loongarch_cpu_default_isa`, `loongarch_cpu_align`, `loongarch_cpu_cache`, and `loongarch_cpu_rtx_cost_data`.

## Integration Points

- Driver and compiler proper both call into this file through the public declarations in `loongarch-opts.h`.
- The resolved `la_target` state is consumed throughout the backend via `TARGET_*` macros and direct field access.
- Diagnostics emitted here define user-visible behavior for conflicting `-m` combinations and multilib fallback.
- Cost model selection here feeds instruction costing and tuning decisions elsewhere in the machine description and backend implementation.
- The attribute handling path in `loongarch-target-attr.cc` ultimately relies on `loongarch_option_override_internal` / `loongarch_target_option_override` behavior that mirrors the same target-resolution model.

## Risks

- The option precedence rules are subtle: configure defaults, `-march`, `-mtune`, `-mfpu`, legacy float flags, `-msimd`, `-mlsx` / `-mlasx`, and ABI fallback all interact, so small edits can easily change user-visible semantics.
- ABI fallback mutates user intent when constraints are incomplete. That keeps builds working, but it also increases the risk of surprising arch/ABI combinations and linker-time failures when multilib coverage is incomplete.
- Several decisions depend on compile-time feature macros and static target tables outside this file. If those tables drift from the logic here, diagnostics and defaults can become inconsistent.
- Generated string assembly uses one shared obstack for diagnostics. That is normal in GCC target code, but it makes helper-returned strings ephemeral and tied to the current call context.
- LA32-specific special cases, especially SIMD exclusion and explicit relocation disabling, are easy regression points when adding new ISA features.

## Test and Build Signals

- The file contains hard compile-time checks for `DEFAULT_ABI_BASE`, `DEFAULT_ABI_EXT`, and `DEFAULT_CPU_ARCH`, so a misconfigured target build fails at compile time rather than silently defaulting.
- Runtime validation signals are explicit: `fatal_error` is used for impossible ABI/ISA combinations and unsupported `native` requests on cross compilers; `warning` / `inform` announce fallback and auto-promotion behavior.
- `gcc_assert` / `gcc_unreachable` guard internal invariants such as known enum ranges and legal cost-string generation.
- The `--help=target -Q` feedback path is maintained by `loongarch_update_gcc_opt_status`, which is a useful signal that resolved target state is expected to round-trip into GCC's option reporting machinery.
- No standalone tests live in this file; confidence depends on backend option tests, multilib coverage, and target-specific compile/driver tests exercising conflicting `-m` combinations.
