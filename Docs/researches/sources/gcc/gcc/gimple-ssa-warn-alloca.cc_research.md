# Research: sources/gcc/gcc/gimple-ssa-warn-alloca.cc

## Purpose
This file implements GCC's `walloca` GIMPLE pass, which warns about problematic uses of `alloca` and variable-length arrays after SSA/range information is available. It diagnoses unbounded allocations, arguments that are zero, definitely-too-large or maybe-too-large sizes, and `alloca` use inside loops.

## Important APIs/data structures
- `pass_walloca`: `gimple_opt_pass` subclass for the warning pass. It carries one behavioral flag, `xlimit_certain_p`, which can restrict the pass to only certain oversize diagnoses.
- `pass_data_walloca`: pass registration data naming the pass `"walloca"` and requiring CFG form.
- `enum alloca_type`:
  - `ALLOCA_OK`
  - `ALLOCA_BOUND_DEFINITELY_LARGE`
  - `ALLOCA_BOUND_MAYBE_LARGE`
  - `ALLOCA_IN_LOOP`
  - `ALLOCA_ARG_IS_ZERO`
  - `ALLOCA_UNBOUNDED`
- `class alloca_type_and_limit`: compact result object pairing a classification with the relevant `wide_int` limit when applicable.
- Helper routines:
  - `warn_limit_specified_p(bool is_vla)`
  - `adjusted_warn_limit(bool idx)`
  - `alloca_call_type(gimple *stmt, bool is_vla)`
  - `in_loop_p(gimple *stmt)`
- Factory entry point: `make_pass_walloca(gcc::context *)`

## Control flow
`gate()` decides whether the pass is even meaningful for the target and warning settings. It compares adjusted warning limits against target `PTRDIFF_MAX`, effectively disabling the pass when the configured limit would be nonsensical.

`execute(function *)` enables ranger, then walks every basic block and every statement in each block. The pass is single-purpose: it filters to `gimple_alloca_call_p(stmt)` and ignores everything else.

For each alloca-like call:
- it computes a user-facing location, adjusted away from system headers
- it distinguishes front-end-created VLAs from explicit `alloca` calls with `gimple_call_alloca_for_var_p`
- it short-circuits based on warning options such as `warn_vla`, `warn_vla_limit`, `warn_alloca`, and `warn_alloca_limit`
- it classifies the call with `alloca_call_type`

`alloca_call_type` drives the main reasoning:
- constant sizes are checked directly against the adjusted limit and zero-size handling
- `BUILT_IN_ALLOCA_WITH_ALIGN_AND_MAX` can use its declared maximum argument
- SSA names with available range data are intersected with an anti-range outside `[0, max_size]` to detect possible oversize allocations
- otherwise the call becomes `ALLOCA_UNBOUNDED` or `ALLOCA_OK` depending on whether the effective limit is below maximum object size

After classification, `execute()` applies one more structural rule: a non-VLA `alloca` that would otherwise be acceptable can still become `ALLOCA_IN_LOOP` if it appears inside a loop and the configured limit is meaningful.

The final `switch` on `alloca_type` emits the specific warning and any follow-up `inform` text. The pass then disables ranger and returns.

## Dependencies
- SSA/range analysis: `ssa.h`, `tree-ssa.h`, `gimple-range.h`
- CFG/loop context: `tree-cfg.h`, `cfgloop.h`
- built-in detection and call accessors: `builtins.h`, `calls.h`, `gimple.h`
- diagnostics and formatting: `diagnostic-core.h`, `gimple-pretty-print.h`, `intl.h`
- constant/range folding helpers: `fold-const.h`
- pass infrastructure: `tree-pass.h`

## Integration points
- Registered via `make_pass_walloca`, so the GCC pass pipeline can schedule it by the pass name `"walloca"`.
- Requires `PROP_cfg` and uses ranger, so it assumes a GIMPLE CFG stage where SSA names and ranges are available.
- Interacts directly with warning options `-Walloca`, `-Walloca-larger-than=`, `-Wvla`, and `-Wvla-larger-than=`.
- Complements `waccess`: both are post-gimplification warning passes, but this file is focused narrowly on dynamic stack allocation size/lifetime patterns rather than general memory accesses.

## Risks
- Precision is range-analysis dependent. Unknown ranges become `ALLOCA_UNBOUNDED` in strict configurations, so warning quality can shift with optimizer/ranger changes.
- The loop heuristic intentionally treats VLAs differently from explicit `alloca`; if front-end lowering changes or new forms appear, the distinction could become stale.
- `adjusted_warn_limit` caches values in a static array indexed by `bool`; that is simple, but it assumes warning-option semantics are stable for the compilation context once the pass runs.
- Zero-size handling depends on target `max_object_size()` and configured limits, so edge cases around target data models are easy to regress.

## Test/build signals
- `pass_data_walloca` and `make_pass_walloca` provide the main build-time evidence that this is a pass-manager-integrated warning pass.
- `set_pass_param` allows a mode that only reports certain oversize cases, so regression tests need to cover both normal and certainty-restricted runs.
- The pass uses `enable_ranger`/`disable_ranger`, which is a good signal that tests should include SSA-name ranges rather than just constants.
- There are no embedded unit tests here; expected behavior is verified through GCC warning tests that exercise constant, ranged, loop-contained, zero-size, and VLA cases.
