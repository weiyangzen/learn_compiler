# Research: sources/gcc/gcc/analyzer/varargs.cc

## Purpose
Implements analyzer modeling for `<stdarg.h>` and related builtins. The file has two connected responsibilities: a state machine that tracks `va_list` lifetime rules (`va_start`, `va_copy`, `va_arg`, `va_end`) for diagnostics, and known-function handlers that model the concrete region/svalue effects needed for interprocedural variadic-argument tracking.

## Important APIs/data structures
- Helpers:
  - `get_va_list_diag_arg`
  - `get_va_copy_arg`
  - `get_stateful_arg`
  - `get_stateful_va_copy_arg`
  - `get_num_variadic_arguments`
  - `representable_in_integral_type_p`
  - `va_arg_compatible_types_p`
  - `maybe_get_var_arg_region`
- State machine:
  - `class va_list_state_machine : public state_machine`
  - states: `m_started`, `m_ended`
  - hooks: `on_stmt`, `can_purge_p`, `on_leak`
  - actions: `on_va_start`, `on_va_copy`, `on_va_arg`, `on_va_end`, `check_for_ended_va_list`
- Diagnostics:
  - `va_list_sm_diagnostic`
  - `va_list_use_after_va_end`
  - `va_list_leak`
  - `va_arg_diagnostic`
  - `va_arg_type_mismatch`
  - `va_list_exhausted`
- Known functions:
  - `make_va_list_state_machine`
  - `kf_va_start`
  - `kf_va_copy`
  - `kf_va_arg`
  - `kf_va_end`
  - `register_varargs_builtins`

## Control flow
There are two major flows.

### State-machine flow
1. `on_stmt` inspects each call-like statement.
2. `IFN_VA_ARG` dispatches to `on_va_arg`; builtin `VA_START`, `VA_COPY`, and `VA_END` dispatch to dedicated handlers.
3. `get_stateful_arg` finds the analyzer svalue representing the hidden implementation region behind a `va_list`.
4. Transitions:
   - `va_start`: `m_start -> m_started`
   - `va_copy`: warn if source already ended, then start the destination
   - `va_arg`: warn on use after `va_end`
   - `va_end`: `m_started -> m_ended`, or warn on repeated `va_end`
5. If a path ends with a started `va_list`, `on_leak` creates `va_list_leak`.

### Region-modeling flow
1. `kf_va_start::impl_call_pre` dereferences the destination `va_list`, allocates a stack `impl_reg`, stores `&impl_reg` into the user object, and initializes `impl_reg` either to the first `var_arg_region` (interprocedural case) or to `UNKNOWN` (analysis entrypoint case).
2. `kf_va_copy::impl_call_pre` normalizes the source `va_list`, checks poison, allocates a fresh destination implementation region, stores its address to the destination, and clones the pointed-to current argument pointer from the old implementation region.
3. `kf_va_arg::impl_call_pre` reads the current pointer from the implementation region, checks poison, resolves the current `var_arg_region`, and either:
   - binds the actual argument to the LHS if type-compatible,
   - emits `va_arg_type_mismatch`,
   - emits `va_list_exhausted`,
   - or leaves the conjured LHS alone for top-level entrypoint analysis.
4. After a successful extraction, it advances the implementation-region pointer to the next `var_arg_region`; after a problem, it writes `UNKNOWN` to suppress cascaded warnings.
5. `register_varargs_builtins` wires the handlers into the known-function manager.

## Dependencies
- Includes many analyzer subsystems: state machines, pending diagnostics, call details, checker paths, supergraph, diagnostic manager, exploded graph, region model, store, program state
- Uses GCC GIMPLE and tree facilities for builtin recognition and type checks
- Relies on analyzer region kinds such as `frame_region`, `var_arg_region`, and stack-allocated alloca regions created by the manager

## Integration points
- Integrates tightly with `region_model` and `region_model_manager` for stack regions, dereferences, poison checks, and store updates
- Uses analyzer state-machine infrastructure for lifetime diagnostics
- Uses checker-path event descriptions to produce richer diagnostic traces, including custom call events that report the number of variadic arguments
- Depends on interprocedural call modeling: caller variadic arguments are represented as `var_arg_region` children in the callee frame

## Risks
- The model intentionally “abuses” types for `va_list` implementation regions, so type mismatches are managed by convention rather than strict typing
- Precision differs sharply between interprocedural and entrypoint cases; top-level analysis paths fall back to unknowns to control state explosion
- `va_arg_compatible_types_p` encodes a narrow compatibility policy; unusual ABI/promotion corner cases could misdiagnose
- `kf_va_arg` suppresses future warnings by overwriting the implementation region with `UNKNOWN` after one problem, which reduces cascaded noise but can hide later distinct misuse
- `get_va_copy_arg` depends on target-dependent `va_list` representation details via type inspection

## Test/build signals
- Heavily commented implementation with explicit objectives, suggesting broad analyzer test coverage
- Multiple dedicated warning options appear: `OPT_Wanalyzer_va_list_use_after_va_end`, `OPT_Wanalyzer_va_list_leak`, `OPT_Wanalyzer_va_arg_type_mismatch`, `OPT_Wanalyzer_va_list_exhausted`
- Uses `gcc_assert` in helper paths and relies on analyzer path-reporting infrastructure, so regressions would likely show up in warning text and path-shape tests
