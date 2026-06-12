# Research: sources/gcc/gcc/config/rs6000/rs6000-call.cc

## Purpose
This file is the RS/6000 and PowerPC call-lowering core for GCC. It decides how arguments and return values move across the ABI boundary, builds `va_list` support for SysV/V.4 style varargs, emits special calling-sequence helpers such as multiple-inheritance thunks, and provides shared call-side utilities such as endian-aware vector selector construction and split-stack argument pointer handling. The file header also states that it participates in built-in instruction handling, but the dominant responsibility in the inspected code is ABI and call frame behavior.

## Important APIs and data structures
`CUMULATIVE_ARGS` is the central state object. `init_cumulative_args` seeds its word count, FP/vector register cursors, prototype state, stdarg state, and call-cookie flags. Most later routines treat it as the single source of truth for where the next argument can be placed.

`rs6000_discover_homogeneous_aggregate` and the local helper `rs6000_aggregate_candidate` classify aggregates into homogeneous FP or vector cases. That classification feeds alignment, pass-in-register decisions, and some ABI diagnostics for C++ corner cases such as zero-width bitfields and ignored empty bases.

The main exported hooks are `rs6000_function_arg`, `rs6000_function_arg_advance`, `rs6000_arg_partial_bytes`, `rs6000_pass_by_reference`, `rs6000_function_arg_boundary`, `rs6000_function_arg_padding`, `rs6000_return_in_memory`, `rs6000_return_in_msb`, `setup_incoming_varargs`, `rs6000_build_builtin_va_list`, `rs6000_va_start`, `rs6000_gimplify_va_arg`, `rs6000_internal_arg_pointer`, and `rs6000_output_mi_thunk`.

Special helper routines capture ABI-specific cases:
- `abi_v4_pass_in_fpr` handles SysV/V.4 FP register eligibility.
- `rs6000_darwin64_record_arg_*` recurse through structs for the Darwin64 by-value aggregate ABI.
- `rs6000_psave_function_arg`, `rs6000_mixed_function_arg`, and `rs6000_finish_function_arg` build `PARALLEL` RTL descriptions when an argument occupies mixed register/memory locations.

## Control flow
The call path starts with `init_cumulative_args`, which records ABI, prototype, longcall/PLT attributes, and GNU attribute tracking bits. Each argument is then classified by `rs6000_function_arg`, which branches first on exceptional types such as MMA operands, then on vector/homogeneous aggregate cases, then on Darwin64 struct recursion, then on ABI families (`ABI_V4` versus AIX/ELFv2/Darwin).

`rs6000_function_arg_advance_1` mirrors placement decisions and mutates the cumulative state after each argument. GCC relies on the placement routine and the advance routine staying in lockstep; a mismatch would corrupt later register assignments or partial-stack accounting.

The stack-space decision for register save areas is layered on top of argument classification. `rs6000_parm_needs_stack` simulates parameter arrival by reusing `rs6000_function_arg`, `rs6000_arg_partial_bytes`, and `rs6000_function_arg_advance`, and `rs6000_function_parms_need_stack` walks an entire function signature to decide whether ELFv2 may omit the register parameter save area.

Varargs handling is split into three phases:
- `setup_incoming_varargs` saves incoming register arguments into a save area and records offsets.
- `rs6000_va_start` initializes the target-specific `va_list` fields.
- `rs6000_gimplify_va_arg` lowers `va_arg` by selecting between saved-register and overflow-area access, including special cases for zero-sized types, split complex arguments, register alignment oddities, big-endian right alignment, and strict-alignment memcpy fallbacks.

Late in the file, `rs6000_internal_arg_pointer` handles `-fsplit-stack` by materializing a preserved pseudo for the incoming argument pointer, and `rs6000_output_mi_thunk` emits a minimal tail-jumping thunk that adjusts `this`, optionally follows a vcall offset through the vtable, and then emits a sibling call.

## Dependencies
This file depends heavily on GCC middle-end and backend headers: trees, RTL, gimple, CFG/SSA support, call expansion helpers, target hooks, attributes, diagnostic helpers, and the RS/6000 private declarations in `rs6000-internal.h`.

It uses many target-global knobs and macros rather than local configuration objects: `DEFAULT_ABI`, `TARGET_64BIT`, `TARGET_ALTIVEC_ABI`, `TARGET_HARD_FLOAT`, `TARGET_MACHO`, `TARGET_XL_COMPAT`, `FLOAT128_*` helpers, and ABI register number constants. That means behavior changes when option parsing or target hook setup changes elsewhere.

The file also depends on generic GCC services such as `lang_hooks`, `targetm.calls`, `cgraph_node`, `fold_build_pointer_plus_hwi`, `emit_move_insn`, `assign_stack_local`, and builtin declaration helpers for lowering `memcpy` in strict-alignment `va_arg` cases.

## Integration points
This is a primary implementation of target call hooks declared in `rs6000-internal.h` and wired into the RS/6000 backend through `targetm.calls`. Front ends and generic middle-end code query it indirectly whenever they need ABI placement, varargs lowering, or thunk emission.

The D, C, and C++ front ends integrate through generic GCC paths rather than direct calls, but C++ is a visible consumer of `rs6000_output_mi_thunk`, and all front ends using varargs on PowerPC consume the `va_list`, `va_start`, and `va_arg` lowering here.

GNU object attribute tracking is also integrated here: `call_ABI_of_interest`, `init_cumulative_args`, and related logic set global `rs6000_passes_*`/`rs6000_returns_struct` flags that other RS/6000 object-emission code uses to describe ABI-relevant behavior.

## Risks
The highest risk is ABI drift between paired routines. `rs6000_function_arg`, `rs6000_function_arg_advance_1`, `rs6000_arg_partial_bytes`, `rs6000_pass_by_reference`, and `rs6000_gimplify_va_arg` all encode overlapping views of the same ABI rules. Changing one without the others can silently miscompile calls.

The Darwin64 recursive struct logic is especially fragile because it reconstructs field packing and mixed FP/GPR allocation manually. Packed structs, ignored fields, vector fields, and historical alignment quirks are all represented here with target-specific state such as `intoffset` and `floats_in_gpr`.

Several paths intentionally preserve historical ABI bugs or extensions for compatibility, such as V.4 two-word alignment quirks, synthetic vector pass-by-reference warnings, and C++ homogeneous-aggregate diagnostics around zero-width bitfields. Those compatibility branches are easy to break with cleanup refactors.

The ELFv2 optimization that elides register parameter save space depends on full simulation of parameter arrival. If that simulation becomes incomplete, prologue generation and varargs access can disagree about stack layout.

## Test/build signals
This file is not a standalone program; its validation signal is successful GCC backend compilation plus ABI-focused tests. Relevant build signals include compilation of the RS/6000 backend, successful regeneration and use of target headers, and target test coverage for calling conventions, varargs, vector arguments, homogeneous aggregates, Darwin64 struct passing, split-stack behavior, and C++ thunk emission.

The file contains multiple internal consistency signals:
- `gcc_assert` checks guard Darwin64 register packing, save-area layout, and thunk emission assumptions.
- `warning (OPT_Wpsabi, ...)` emits ABI-change diagnostics for nonstandard vector behavior.
- `TARGET_DEBUG_ARG` tracing prints detailed placement state and is useful when investigating regressions in testsuite ABI failures.
