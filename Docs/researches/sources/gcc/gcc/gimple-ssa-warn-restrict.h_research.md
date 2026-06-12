# Research: sources/gcc/gcc/gimple-ssa-warn-restrict.h

## Purpose
This header exports the reusable bounds/overlap checker that underpins GCC's `wrestrict` diagnostics. It gives other compilation units a stable declaration for validating destination/source accesses on a GIMPLE call without needing the private modeling classes from `gimple-ssa-warn-restrict.cc`.

## Important APIs/data structures
- `check_bounds_or_overlap(gimple *, tree dst, tree src, tree dstsize, tree srcsize, bool bounds_only = false, bool do_warn = true)`: convenience entry point that constructs its own `pointer_query` from the current function.
- `check_bounds_or_overlap(pointer_query &, gimple *, tree dst, tree src, tree dstsize, tree srcsize, bool bounds_only = false, bool do_warn = true)`: richer overload that reuses an existing pointer-analysis context.
- Both return `opt_code`, indicating which warning family was triggered (`OPT_Wrestrict`, bounds-related warnings, or `no_warning`).

## Control flow
The header contains declarations only. Callers compute the relevant `gimple` call and operand trees, then invoke one of the overloads. The implementation performs object/offset modeling, optional bounds-only checking, optional warning emission, and returns the warning code selected. The dual overloads let pass code either reuse a long-lived `pointer_query` or let the helper construct one internally.

## Dependencies
- Requires GCC core types and declarations for `gimple`, `tree`, `opt_code`, and `pointer_query`.
- Uses only a forward reference to `class pointer_query` in the declaration, keeping the header lightweight for includers that already see the class elsewhere.

## Integration points
- Included by `gimple-ssa-warn-restrict.cc` as its public declaration file.
- Included by `gimple-ssa-warn-access.cc`, which integrates overlap/bounds checking into its broader access-warning machinery.
- Suitable for use by any SSA/GIMPLE warning code that needs to validate a built-in copy or string operation against object bounds and overlap rules.

## Risks
- The API is concise but semantically dense; callers must pass destination/source sizes in the expected meaning or diagnostics will be wrong.
- `bounds_only` and `do_warn` are behavior modifiers that can change the function from a diagnostic emitter into a pure detector. Misuse could accidentally suppress warnings or duplicate them.
- Since the header hides the complexity of the underlying models, callers may underestimate the dependence on `pointer_query` quality and current CFG/SSA context.

## Test/build signals
- The existence of an overload that accepts `pointer_query &` signals intended use inside pass code that already maintains analysis state.
- Because this file is declarations only, build validation is mainly ABI/type compatibility; behavioral validation is indirect through the callers and GCC warning tests.
- The returned `opt_code` makes it straightforward for callers to suppress or chain diagnostics, and tests that assert warning selection indirectly validate this contract.
