# Research: sources/gcc/gcc/gimple-ssa-warn-access.h

## Purpose
This header publishes the small reusable API surface for GCC's SSA-level invalid-access diagnostics. It lets other warning passes and compilation units query string termination, diagnose non-string misuse, emit bound warnings, and invoke the generic access checker without depending on the private implementation details inside `gimple-ssa-warn-access.cc`.

## Important APIs/data structures
- `check_nul_terminated_array(tree, tree, tree = NULL_TREE)`: verifies that a source array is known to be NUL-terminated within an optional bound.
- `warn_string_no_nul(...)`: overloaded for `gimple *` and `tree`; emits diagnostics for arrays/strings lacking a terminating NUL.
- `unterminated_array(tree, tree * = NULL, bool * = NULL)`: identifies the problematic array and can return size/exactness details.
- `maybe_warn_nonstring_arg(tree, gimple *)` and `maybe_warn_nonstring_arg(tree, tree)`: warn when string APIs are passed objects marked or inferred as non-strings.
- `maybe_warn_for_bound(...)`: overloaded helper that turns computed bounds ranges into a concrete warning for either a statement or tree expression.
- `check_access(...)`: exported generic access validator for read/write size checking under an `access_mode`.
- Forward declaration `class access_data;`: allows the helpers to receive richer access metadata without exposing the full class definition here.

## Control flow
The header itself contains no executable logic; its control-flow role is contractual. Other units call the declared helpers after they have derived object sizes, bounds, or source/destination references. The implementation in `gimple-ssa-warn-access.cc` then performs the real analysis and diagnostic emission. Overloads on `gimple *` versus `tree` support both SSA/GIMPLE call sites and more generic tree-expression call sites.

## Dependencies
- Relies on core GCC types already being visible to includers: `tree`, `gimple`, `location_t`, `opt_code`, and `access_mode`.
- Depends on the existence of `wide_int` for optional numeric detail payloads in `warn_string_no_nul`.
- Uses only a forward declaration for `access_data`, minimizing coupling to the implementation class layout.

## Integration points
- Included directly by `gimple-ssa-warn-access.cc` as its public declaration surface.
- Included by `gimple-ssa-warn-restrict.cc`, which reuses access-bound diagnostics while performing overlap/restrict analysis.
- Designed to be consumed by any other SSA-aware diagnostic pass that can compute GCC `tree`/`gimple` operands and wants consistent string/bounds diagnostics.

## Risks
- Because the interface is narrow and type-heavy, misuse is more likely to come from passing semantically wrong arguments than from syntactic misuse.
- The forward-declared `access_data` avoids header churn but hides invariants; callers must understand the implementation contract from surrounding GCC internals or risk partial/inaccurate diagnostics.
- Overloaded APIs for `gimple *` and `tree` reduce duplication but make it easy for future edits to drift in behavior if both paths are not maintained together.

## Test/build signals
- The header guard `GCC_GIMPLE_SSA_WARN_ACCESS_H` shows this is a public GCC-internal interface intended for reuse.
- The presence of only declarations means build success mainly signals type/interface compatibility; behavior must be validated through the implementations and testsuite coverage in users such as `waccess` and `wrestrict`.
- The exported functions correspond directly to warning-producing code paths, so tests that cover string termination, non-string arguments, and access bounds indirectly validate this header contract.
