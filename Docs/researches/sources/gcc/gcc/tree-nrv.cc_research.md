# Research: sources/gcc/gcc/tree-nrv.cc

## Purpose
`tree-nrv.cc` implements GCC's language-independent return-value optimizations for aggregate returns. It performs two related optimizations: named-return-value style replacement inside a callee, and return-slot marking inside a caller when an aggregate-returning call can construct directly into the destination object.

## Important APIs/Data Structures
- `nrv_data_t`: small rewrite context holding the candidate local variable, the function `RESULT_DECL`, and a `modified` flag used while walking statements.
- `finalize_nrv_r`: tree-walk callback that replaces occurrences of the chosen local aggregate with the function result decl.
- `pass_nrv`: GIMPLE optimization pass that searches for a single local aggregate returned everywhere and rewrites the function to construct into `DECL_RESULT`.
- `dest_safe_for_nrv_p(gcall *)`: helper for the caller-side optimization; checks whether the assignment target of an aggregate-returning call is safe to reuse as the return slot.
- `pass_return_slot`: pass that sets `gimple_call_return_slot_opt` on eligible aggregate-returning calls.
- `make_pass_nrv` and `make_pass_return_slot`: pass factory entry points for the pass manager.

## Control Flow
`pass_nrv::execute` first rejects functions that do not return aggregates in memory, return a GIMPLE register type, already have a frontend-named result, or have an addressable `RESULT_DECL`. It then scans every basic block looking for:
- `greturn` statements that must all return the canonical `RESULT_DECL`.
- Assignments to `RESULT_DECL` that must all copy from the same local automatic variable.
- Any writes into subcomponents of `RESULT_DECL`, which force bailout.

If a single suitable local variable is found, the pass dumps the substitution, removes direct `found -> result` copies, walks all remaining statements with `finalize_nrv_r`, removes now-dead clobbers of the old variable, updates modified statements, and installs a `DECL_VALUE_EXPR` from the old variable to the result decl for debug/value tracking.

`pass_return_slot::execute` is simpler. It scans for aggregate-returning calls with an LHS, skips internal functions, checks that the destination base object is not clobbered or used by the call via `dest_safe_for_nrv_p`, and sets the per-call return-slot optimization flag accordingly.

## Dependencies
- GIMPLE and SSA infrastructure: `gimple.h`, `gimple-iterator.h`, `gimple-walk.h`, `ssa.h`.
- Pass framework: `tree-pass.h`.
- Tree helpers and ABI queries: `tree.h`, `backend.h`, `internal-fn.h`.
- Dump support: `tree-pretty-print.h`.

## Integration Points
- `pass_nrv` runs on SSA+CFG GIMPLE and assumes earlier gimplification has normalized returns through `RESULT_DECL`.
- The rewritten function body feeds directly into later SSA and expansion passes; removing copies changes both optimization opportunities and eventual ABI-level aggregate return codegen.
- `pass_return_slot` communicates with later expansion/codegen through `gimple_call_return_slot_opt_p`, letting the caller side share storage with the callee's aggregate return slot when safe.

## Risks
- The optimization is deliberately conservative. Broadening candidate detection without preserving all bailout conditions risks visible aliasing changes, especially if the destination address escaped earlier.
- Offloading and unusual frontend lowering already forced a defensive bailout for returns not using `RESULT_DECL`; similar corner cases are likely elsewhere.
- Removing clobbers and rewriting `DECL_VALUE_EXPR` affects debug quality and lifetime tracking, so regressions may appear in debuggability rather than generated code alone.

## Test/Build Signals
- Tree dumps for the `nrv` pass should show `NRV Replaced` diagnostics when the optimization fires.
- Good regression coverage includes aggregate returns with a single local candidate, multiple return variables, address-taken locals, component writes into the result object, and aggregate-returning calls whose destination aliases call operands.
- Build or verifier issues would likely surface as stale SSA uses after statement removal or incorrect ABI handling in later expansion if a return-slot mark is applied unsafely.
