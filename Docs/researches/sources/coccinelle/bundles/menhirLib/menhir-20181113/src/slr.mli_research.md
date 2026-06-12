# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/slr.mli

## Purpose
This interface exposes the SLR(1) diagnostic entry point used to test whether the current grammar is conflict-free under SLR lookahead.

## Important APIs/Data Structures
- `check : unit -> unit` is the only public API.
- The comments document the conceptual model: extend LR(0) states with FOLLOW-based lookahead and report whether the grammar belongs to the SLR(1) class.

## Control Flow
- Interface-only file. The observable control flow is that `check` performs analysis and reports through Menhir's logging machinery rather than returning structured data.

## Dependencies
- No concrete types are exposed in the signature, which keeps downstream users decoupled from internal automaton structures.

## Integration Points
- This signature is designed for optional analysis hooks, not parser generation.
- Callers only need to know that invoking `check` can emit diagnostics.

## Risks
- Because the API returns `unit`, consumers cannot inspect conflict details programmatically.
- The interface leaves all logging and side-effect behavior implicit in comments.

## Test/Build Signals
- The narrow signature suggests the module is exercised indirectly by CLI diagnostics and log-level integration.
