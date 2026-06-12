# Research: sources/gcc/gcc/analyzer/engine.h

## Purpose
`engine.h` is the minimal public header for this analyzer execution unit. It exposes the single external entrypoint `ana::run_checkers()`, which triggers the whole analyzer pipeline implemented in `engine.cc`.

## Important APIs/data structures
- `extern void run_checkers ();` is the only declared API (line 26). It is the boundary between the rest of GCC and the analyzer engine implementation.
- The header deliberately declares no classes or state; all engine objects (`engine`, `exploded_graph`, `impl_region_model_context`, `extrinsic_state`, `analysis_plan`) live in implementation or other headers.

## Control flow
From the declaration alone, control flow is opaque, but the paired implementation in the listed `engine.cc` shows that `run_checkers()`:
1. sets up optional logging,
2. invokes `impl_run_checkers`,
3. runs graph construction and worklist analysis,
4. emits saved diagnostics,
5. closes any owned log sink and restores `input_location`.

So this header's role is not to define behavior, but to provide the stable callable surface for the pass driver.

## Dependencies
- It has no includes beyond the header guard and namespace wrapper.
- This minimalism means all heavy analyzer/GCC dependencies are intentionally hidden from include sites, reducing compile-time coupling.

## Integration points
- Other GCC code can include this header and call `ana::run_checkers()` without needing to know analyzer internals.
- The implementation side ties that call into logging, checker registration, supergraph construction, exploded-graph exploration, and deferred diagnostic emission in `engine.cc`.

## Risks
- The API surface is intentionally tiny, which is good for coupling but means callers have no structured way to configure execution beyond global flags/options already established elsewhere.
- Because the header exposes only a procedure and no result object, all outcomes are side effects: warnings, dump files, stats, and global analyzer state.

## Test/build signals
- The header is straightforward and low-risk to compile; the meaningful test/build signals live in `engine.cc`.
- Its simplicity is itself a signal: any ABI/API change here would be significant because this is the advertised analyzer entrypoint boundary.
