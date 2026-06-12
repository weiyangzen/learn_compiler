# Research: sources/gcc/gcc/config/loongarch/loongarch-driver.cc

## Purpose
This file implements GCC driver-side helper functions for LoongArch machine-option preprocessing. It parses machine-option arguments into the shared `la_target` model, records deferred floating-point/SIMD flags, normalizes the final machine-option set, and returns spec strings that the generic driver injects into later stages.

## Important APIs/data structures
- `static int no_link`: tracks whether the invocation is likely to skip startfile-linked artifacts.
- `extern struct obstack opts_obstack`: driver-owned allocation arena used for generated spec strings.
- `la_driver_init(...)`: initializes `la_target` to unset values.
- `driver_set_no_link(...)`: marks the invocation as link-avoiding.
- `driver_set_m_parm(int argc, const char **argv)`: parses a single `-m...=` value into the appropriate field of `la_target`.
- `driver_record_deferred_opts(struct loongarch_flags *flags)`: scans deferred boolean options such as `-mlsx`, `-mlasx`, and float-mode switches.
- `driver_get_normalized_m_opts(...)`: computes and emits the canonical machine-option spec fragment.
- `struct loongarch_flags`: not defined here, but populated for consumption by `loongarch_config_target`.

## Control flow
Driver specs first call `la_driver_init()` to clear `la_target` using `loongarch_init_target(...)`. As the spec engine encounters `-mabi=`, `-march=`, `-mtune=`, `-mfpu=`-style, SIMD, and code-model options, it routes them to `driver_set_m_parm()`, which linearly scans the relevant string table and records the matching enum index in `la_target`.

Later, `driver_get_normalized_m_opts()` performs the actual normalization. It rejects unexpected arguments, builds a temporary `loongarch_flags` structure via `driver_record_deferred_opts()`, and calls `loongarch_config_target(&la_target, &flags, !no_link)`. After target configuration completes, it appends a spec string into `opts_obstack` that first clears conflicting raw flags (`-mlsx`, `-mno-lsx`, float mode toggles, etc.) and then emits one normalized form each for ABI, architecture, FPU extension, SIMD extension, code model, and tune setting.

## Dependencies
- GCC driver infrastructure from `obstack.h`, `opts.h`, and `diagnostic-core.h`.
- LoongArch option/configuration helpers from `loongarch-opts.h`.
- Shared string tables and target state wired through `loongarch-driver.h`.
- The global deferred-option vector `la_deferred_options`, consumed as `vec<cl_deferred_option>`.

## Integration points
- Invoked exclusively from driver spec functions registered in `loongarch-driver.h`.
- Uses the same property tables as frontend/backends, ensuring that driver normalization produces option spellings consistent with diagnostics and predefined macros.
- `no_link` influences `loongarch_config_target` through the `!no_link` argument, allowing option resolution to account for startfile/default-library behavior.

## Risks
- `driver_set_m_parm()` depends on exact string-table coverage and uses `gcc_unreachable()` for unmatched option families; stale or incomplete tables can turn user input into hard failures.
- Deferred option handling is selective. If new boolean machine flags are introduced and not recorded here, normalized output can become inconsistent with the actual command line.
- The normalization output is hand-built as a spec string. Small formatting errors would produce driver misbehavior that is hard to debug from frontend symptoms alone.
- `no_link` is a coarse heuristic based on a few driver flags; unusual driver invocations that also suppress standard link behavior may not be modeled precisely.

## Test/build signals
- Effective coverage comes from driver self-spec tests that compare rewritten machine options and multilib selection.
- The explicit error string for unexpected arguments to `get_normalized_m_opts` gives a direct negative-path test signal.
- Build correctness depends on driver-visible globals like `opts_obstack` and `la_deferred_options` still matching GCC driver internals.
