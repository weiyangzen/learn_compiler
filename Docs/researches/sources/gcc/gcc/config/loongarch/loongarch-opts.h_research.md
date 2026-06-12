# Research: sources/gcc/gcc/config/loongarch/loongarch-opts.h

## Purpose

This header defines the public LoongArch option-handling interface shared by the driver, compiler proper, and target code. It exposes the normalized target state, option-resolution entry points, helper data structures for legacy option flags, and a large set of convenience macros that let the rest of the backend query the resolved target configuration through `la_target`.

## Important APIs and Data Structures

- `extern struct loongarch_target la_target` is the backend-global resolved target configuration.
- `extern const struct loongarch_rtx_cost_data *loongarch_cost` publishes the active cost table selected after tuning resolution.
- `loongarch_init_target(...)`, `loongarch_config_target(...)`, `loongarch_target_option_override(...)`, `loongarch_update_gcc_opt_status(...)`, `loongarch_parse_mrecip_scheme(...)`, and `loongarch_init_misc_options(...)` define the main option pipeline implemented in `loongarch-opts.cc`.
- `struct loongarch_flags` is a compact carrier for legacy or side-channel option state: `flt`/`flt_str` represent float mode requests and `sx[2]` carries signed SIMD toggles such as `-mlsx` / `-mno-lsx`.
- `SX_FLAG_TYPE(x)` normalizes positive and negative SIMD flag encodings to their feature kind.
- `TARGET_CMODEL_*`, `TARGET_HARD_FLOAT`, `TARGET_SOFT_FLOAT`, `TARGET_SINGLE_FLOAT`, `TARGET_DOUBLE_FLOAT`, `TARGET_32BIT`, `TARGET_64BIT`, `TARGET_TLS_DESC`, `ISA_HAS_LSX`, `ISA_HAS_LASX`, and tune-specific predicates like `TARGET_uARCH_LA464` / `TARGET_uARCH_LA664` are the main query surface used by machine descriptions and backend C/C++ code.
- Assembler capability defaults such as `HAVE_AS_EXPLICIT_RELOCS`, `HAVE_AS_SUPPORT_CALL36`, `HAVE_AS_MRELAX_OPTION`, `HAVE_AS_COND_BRANCH_RELAXATION`, `HAVE_AS_TLS`, `HAVE_AS_TLS_LE_RELAXATION`, and `HAVE_AS_16B_ATOMIC` provide fallback zero values when configure-time probes did not define them.

## Control Flow

1. Inclusion is split by environment: the C++-heavy `loongarch-def.h` and option APIs are hidden from `libgcc` / target runtime library builds via `IN_LIBGCC2`, `IN_TARGET_LIBS`, and `IN_RTS`.
2. For normal backend compilation, clients include this header to gain access to the option-resolution functions and the global target state.
3. Most consumers do not call complex logic directly; instead they use the `TARGET_*` and `ISA_HAS_*` macros, which read the already-resolved fields of `la_target`.
4. The header therefore acts as the contract boundary between option resolution in `loongarch-opts.cc` and code generation logic in the rest of the target.

## Dependencies

- Depends on `loongarch-def.h` for the definitions of `struct loongarch_target`, ABI/ISA enums, and `gcc_options`-related target fields.
- Exposes `HOST_WIDE_INT` and `gcc_options`-based APIs, so it assumes GCC core types are available before or through transitive inclusion.
- References `loongarch_rtx_cost_data`, which is defined in `loongarch-tune.h` through `loongarch-def.h` / related target headers.

## Integration Points

- Included by target implementation files and machine-description-adjacent code that need to test current arch, ABI, FPU, SIMD, TLS, or code model state.
- The declarations here connect the GCC driver and compiler proper to the shared option-resolution implementation.
- The fallback assembler capability macros integrate configure-time probe results into backend conditionals even when some probes are absent.
- `TARGET_DO_OPTIMIZE_BLOCK_MOVE_P` bridges macro-style backend checks to the concrete function declared in `loongarch-protos.h`.

## Risks

- The macros directly expose the shape of `la_target`, so structural changes to `loongarch_target` or enum meanings ripple widely across the backend.
- Because many predicates are simple macro comparisons, they assume `la_target` has already been fully normalized. Using them too early in initialization would yield misleading results.
- The environment guards around `loongarch-def.h` are necessary because that header is C++-only; accidental inclusion into target libraries would break builds.
- Capability defaults silently become `0` when a probe macro is missing. That is safe, but it can mask accidental configure integration regressions by degrading features instead of failing hard.

## Test and Build Signals

- The guarded inclusion model is itself a build signal: successful library/runtime builds depend on these preprocessor exclusions working correctly.
- The large set of `TARGET_*` macros suggests backend tests and `.md` predicates depend on this header heavily; regressions here would surface broadly as compile failures or changed codegen.
- Default-zero assembler capability macros provide predictable build behavior across partially featured toolchains.
- No executable logic is defined here beyond macros, so validation mainly comes from compilation success and downstream option/codegen tests rather than direct unit tests.
