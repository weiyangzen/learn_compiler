# Research: sources/gcc/gcc/tree-ssa-dce.h

## Purpose
This header exposes the lightweight public DCE helper implemented in `tree-ssa-dce.cc`. It is intentionally separate from the full pass registration API and exists so other optimization code can trigger a focused dead-def cleanup from a bitmap worklist.

## Important APIs and data structures
- `simple_dce_from_worklist (bitmap worklist, bitmap need_eh_cleanup = nullptr)`: consumes a bitmap of SSA-name versions whose defining statements may now be dead, recursively discovers additional dead defs, removes dead PHIs/statements, and optionally reports blocks needing EH-edge cleanup.
- The header introduces no new data structures; it relies on the existing GCC `bitmap` abstraction.

## Control flow
There is no local executable control flow in the header. Callers gather candidate SSA versions, pass them in a `bitmap`, and the implementation in `tree-ssa-dce.cc` performs the iterative deletion work. If the optional second bitmap is supplied, the implementation sets bits for blocks whose thrown-exception edges may now be removable.

## Dependencies
- Requires the `bitmap` type to be visible before inclusion.
- Guarded by `TREE_SSA_DCE_H`.
- Coupled directly to `tree-ssa-dce.cc`, where the exported function is defined.

## Integration points
- Used by other optimization passes that have already invalidated specific defs and want a cheap localized dead-code cleanup without running full tree DCE.
- The optional EH-cleanup bitmap lets callers compose this helper with later CFG/EH maintenance rather than forcing immediate cleanup inside the helper itself.
- Because the full DCE passes are not declared here, the header stays focused on reusable utility behavior rather than pass construction.

## Risks
- The API assumes the incoming bitmap contains SSA-name versions, not arbitrary statement identifiers; misuse would fail semantically in the implementation rather than at the type level.
- Because the helper is intentionally cheaper than full DCE, callers must not assume it handles all control-dependence or global liveness cases.
- If a caller ignores the optional EH-cleanup information after deleting throwing statements, CFG consistency work may be deferred incorrectly.

## Test/build signals
- Primary build signal is successful compilation and linkage for callers that include the header and invoke `simple_dce_from_worklist`.
- There are no inline checks in the header; runtime validation and dump/statistics behavior live entirely in the `.cc` implementation.
