# Research: sources/gcc/gcc/tree-ssa-dse.h

## Purpose
`tree-ssa-dse.h` is the small public interface for tree SSA dead store elimination support code. It exposes the store-classification result type and a pair of helper entry points so other GCC passes can query DSE liveness and delete dead/redundant assignments using the same cleanup conventions as the main DSE pass.

## Important APIs/data structures
- `enum dse_store_status`: tri-state result used by callers to distinguish definitely live stores, definitely dead stores, and stores that may be partially dead.
- `dse_classify_store(ao_ref *, gimple *, bool, sbitmap, bool * = NULL, tree = NULL)`: analyzes a store represented by an `ao_ref` and a GIMPLE statement, with optional byte tracking and region-boundary stop point.
- `delete_dead_or_redundant_assignment(gimple_stmt_iterator *, const char *, bitmap = NULL, bitmap = NULL)`: removes an assignment and optionally records EH and abnormal-edge cleanup work.

## Control flow
- The header itself contains no executable flow; its role is to define the contract between `tree-ssa-dse.cc` and external users.
- Expected caller flow is:
  1. Build an `ao_ref` describing the write.
  2. Call `dse_classify_store` to decide whether the store is dead, partially dead, or live.
  3. If removal is legal, call `delete_dead_or_redundant_assignment` so virtual defs, SSA defs, and CFG cleanup bookkeeping are handled consistently.

## Dependencies
- Depends on GCC internal types without including their defining headers directly here: `ao_ref`, `gimple`, `sbitmap`, `tree`, `bitmap`, and `gimple_stmt_iterator`.
- Because this is a GCC-internal header, it assumes includers already have the relevant compiler IR headers in scope.

## Integration points
- Serves as the bridge from the main DSE implementation to any other pass that wants DSE classification or deletion behavior.
- The optional `bitmap` parameters on deletion expose integration with EH-edge and abnormal-call-edge cleanup pipelines rather than forcing immediate CFG mutation.
- The default parameters show intended flexible use: callers can ignore clobber diagnostics or stop-at-vuse boundaries when they do not need them.

## Risks
- The interface is compact but low-level. Callers must construct correct `ao_ref` inputs and respect GIMPLE/SSA invariants; misuse could produce invalid liveness conclusions.
- Forward declarations are implicit rather than explicit, so include-order assumptions matter. This is normal inside GCC, but it makes the header sensitive to surrounding internal includes.
- The tri-state result can be misused if callers treat `DSE_STORE_MAYBE_PARTIAL_DEAD` as fully dead instead of routing it to a trimming path.

## Test/build signals
- The header includes a normal include guard `GCC_TREE_SSA_DSE_H`, so it is designed for broad internal reuse.
- API shape reflects build-time expectations from `tree-ssa-dse.cc`: bitmap-based cleanup, SSA-aware iterators, and optional byte tracking via `sbitmap`.
- There are no standalone tests here; validation comes indirectly from passes that include the header and from GCC dump/testing coverage of DSE-driven transformations.
