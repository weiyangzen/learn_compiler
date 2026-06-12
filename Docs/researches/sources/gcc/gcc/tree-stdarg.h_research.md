# Research: sources/gcc/gcc/tree-stdarg.h

## Purpose
This header defines the small state bundle used by the stdarg optimization pass to track `va_list` variables, escape state, and computed register-save sizing while walking a function.

## Important APIs/Data Structures
- `struct stdarg_info`:
  - `bitmap va_list_vars`: tracked original `va_list` variables and SSA names.
  - `bitmap va_list_escape_vars`: temporaries derived from `va_list` values whose later uses must be checked for escapes.
  - `basic_block bb`: current block being analyzed.
  - `int compute_sizes`: tri-state analysis state controlling whether precise size computation is possible.
  - `int va_start_count`: number of `va_start` sites in the function.
  - `bool va_list_escapes`: sticky conservative fallback flag.
  - `int *offsets`: cached per-SSA-name offsets used by pointer-bump analysis.
  - `basic_block va_start_bb` and `tree va_start_ap`: only meaningful when there is exactly one `va_start`.

## Control Flow
The struct is filled and mutated by `tree-stdarg.cc`. It begins zero-initialized, accumulates discovered `va_start` sources and `va_list` variables, is updated as blocks are scanned, and drives the decision between precise register-save sizing and conservative “save all” fallback.

## Dependencies
- Requires GCC bitmap, CFG, and tree types to be available before inclusion.
- It is consumed exclusively by the stdarg optimization/lowering implementation in `tree-stdarg.cc`.

## Integration Points
`stdarg_info` is the shared analysis context passed through helper functions like `va_list_counter_bump()`, `check_va_list_escapes()`, and backend-specific stdarg hooks. It is the glue that lets block-local pattern matching contribute to function-wide save-size decisions.

## Risks
- `offsets` is indexed by SSA version numbers, so it assumes the current function’s SSA namespace remains stable during analysis.
- Several fields are meaningful only under specific preconditions, especially `va_start_bb` and `va_start_ap` when `va_start_count == 1`; misuse outside those conditions would produce unsound reasoning.

## Test/Build Signals
Build-time confidence is simply successful compilation of stdarg helpers against this shared state. Runtime confidence comes from consistent offset caching, correct escape propagation, and predictable fallback to conservative sizing when `va_list_escapes` becomes true.
