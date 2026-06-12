# Research: sources/gcc/gcc/fold-const-call.h

## Purpose
This header exposes the public interface for folding calls to GCC built-in and internal functions with constant arguments. It is intentionally small: consumers pass a `combined_fn`, result type, and one to three argument trees, and receive a folded constant tree or `NULL_TREE` from the implementation.

## Important APIs/Data Structures
- `tree fold_const_call (combined_fn, tree, tree)` folds one-argument calls.
- `tree fold_const_call (combined_fn, tree, tree, tree)` folds two-argument calls.
- `tree fold_const_call (combined_fn, tree, tree, tree, tree)` folds three-argument calls.
- `tree build_cmp_result (tree type, int res)` canonicalizes comparison results to -1, 0, or 1 in the requested tree type.
- The interface relies on GCC's `tree` representation and `combined_fn` enumeration of built-in/internal functions.

## Control Flow
The header has no implementation control flow. It selects behavior by overload arity at compile time; runtime dispatch happens inside `fold-const-call.cc`, where each overload switches on the `combined_fn` and argument constant kinds.

## Dependencies
- Requires prior declarations for `tree` and `combined_fn`, typically provided by GCC core headers and combined-function definitions included by callers.
- Protected by `GCC_FOLD_CONST_CALL_H` include guards.
- The declarations depend on the implementation file for MPFR/MPC-backed math folding, string/memory builtin folding, vector folding, and internal function folding.

## Integration Points
- Included by constant folding and simplification code that wants to fold a call without depending on the full implementation details.
- The overload set mirrors the supported call arities in `fold-const-call.cc`; additional arities would require this header and the implementation to change together.
- `build_cmp_result` is shared by string and memory comparison folding so callers or nearby folding code can build canonical comparison constants consistently.

## Risks
- The API returns `NULL_TREE` for "cannot fold"; callers must preserve the original call rather than treating null as a constant result.
- All semantic safety checks are in the implementation, so callers should not pre-assume that constant arguments always fold.
- The fixed arity overloads mean functions with more than three arguments are outside this interface unless represented through another folding path.

## Test/Build Signals
- Header build coverage comes from any file including the folding interface; signature drift would surface as compile errors.
- Functional tests belong to `fold-const-call.cc` users and should verify that each overload returns constants only for safe folds and `NULL_TREE` otherwise.
- Comparison-result users should check negative, zero, and positive input normalization across result integer types.
