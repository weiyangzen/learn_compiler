# Research: sources/gcc/gcc/ccmp.h

## Purpose
`ccmp.h` is the minimal public interface for GCC's conditional-compare expander. It exposes the single service other code needs: attempt to lower a gimple boolean expression into a target-specific conditional-compare RTL result.

## Important APIs/Data Structures
The only declaration is:

- `rtx expand_ccmp_expr (gimple *, machine_mode);`

That signature captures the contract. The caller supplies a gimple statement representing the candidate boolean expression and the desired scalar result mode. The callee either returns an RTL value representing the expanded result or `NULL_RTX` when the expression is not legal or the target cannot support the requested lowering.

No new data structures are introduced here; the header intentionally reuses GCC's existing `gimple`, `machine_mode`, and `rtx` abstractions.

## Control Flow
The header contains no implementation control flow, but the interface implies a speculative optimization path. Callers invoke `expand_ccmp_expr` expecting failure to be normal and non-fatal. That means the surrounding lowering code must have a fallback path for ordinary compare and branch or compare and set expansion when CCMP emission declines.

## Dependencies
`ccmp.h` depends on the surrounding compilation unit already having visibility into GCC's core gimple and RTL types. It is tightly coupled to target instruction-selection logic even though the hook declarations themselves live elsewhere.

## Integration Points
This header connects general RTL expansion code to the specialized logic in `ccmp.cc`. Any pass that wants target-optimized lowering for chained boolean comparisons includes this header and treats the implementation as an optional fast path.

Its small surface area makes the integration boundary intentionally narrow, which reduces accidental coupling outside the conditional-compare feature.

## Risks
The main risk is false assumptions by callers. Because the API surface is only one function, it is easy to over-assume that any boolean expression is a candidate. In practice, the implementation requires specific gimple shapes, same-basic-block provenance, and target support.

Another risk is that the bare declaration communicates nothing about fallback expectations unless the caller already knows the convention that `NULL_RTX` means "not expanded."

## Test/Build Signals
Build validation is straightforward: if translation units can see `gimple`, `machine_mode`, and `rtx`, the header is trivial to include. Runtime validation depends entirely on end-to-end code-generation tests that call into `expand_ccmp_expr` and confirm that failure is handled cleanly by the caller.
