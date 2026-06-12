# Research: sources/gcc/gcc/gimple-low.h

## Purpose
`gimple-low.h` is the small public header for the GIMPLE lowering pass. It exposes the control-flow query helpers and declaration-recording helpers implemented in `gimple-low.cc`, allowing other GCC components to reason about lowered fallthrough behavior and to register variables into function-local declaration tables.

## Important APIs and data structures
- `bool gimple_stmt_may_fallthru (gimple *)`: answers whether execution can continue past a particular GIMPLE statement.
- `bool gimple_seq_may_fallthru (gimple_seq)`: sequence-level wrapper that inspects the last non-debug statement.
- `void record_vars_into (tree, tree)`: records a chain of declarations into a specific function object.
- `void record_vars (tree)`: shorthand for recording declarations into `current_function_decl`.

The header does not define new structs or classes; its role is to publish a narrow interface from the lowering implementation.

## Control flow
There is no executable control flow in the header itself. Conceptually, the two fallthrough helpers expose the same conservative control-flow reasoning that `gimple-low.cc` uses internally while flattening binds, normalizing returns, and handling try/catch constructs. The variable-recording helpers expose the bookkeeping step used during bind lowering to make local declarations visible to the surrounding function.

## Dependencies
- Depends on the `gimple` and `gimple_seq` types plus `tree`, which are expected to be available from including translation units.
- Protected by the include guard `GCC_GIMPLE_LOW_H`.
- Acts as the declaration-side dependency edge from users of lowering helpers back to `gimple-low.cc`.

## Integration points
- Included by `gimple-low.cc` itself to match declarations with definitions.
- Intended for any pass or helper that needs a simple fallthrough query over lowered GIMPLE or needs to register local declarations without reaching into `gimple-low.cc` internals.
- Its small surface suggests the rest of lowering behavior stays private to the implementation file, making these four functions the stable inter-file contract.

## Risks
- Because the header relies on ambient type availability rather than including the defining headers itself, misuse or include-order mistakes in consumers could produce build fragility.
- The API names are generic and low-level; if later code assumes they perform precise CFG analysis rather than conservative heuristics, callers could make incorrect optimization decisions.
- `record_vars_into` and `record_vars` expose mutation of function-local declaration tables, so accidental use outside lowering or related setup code could create duplicated or inconsistent declaration registration.

## Test/build signals
- The include guard is the primary compile-time correctness signal for the header itself.
- Link-time coverage comes from any translation unit calling `gimple_stmt_may_fallthru`, `gimple_seq_may_fallthru`, `record_vars_into`, or `record_vars`; missing definitions would fail quickly at link stage.
- Because the header publishes only declarations, functional validation depends on behavior exercised through `gimple-low.cc` and any callers that depend on these helpers during GIMPLE lowering or CFG preparation.
