# Research: sources/gcc/gcc/run-rtl-passes.h

## Purpose
`run-rtl-passes.h` is the declaration header for invoking a subset or continuation of GCC RTL passes directly from frontend-side code.

## Important APIs/Data Structures
- Declares `extern void run_rtl_passes(char *initial_pass_name);`.
- The argument contract is ownership-bearing: the implementation takes responsibility for freeing the passed string.

## Control Flow
- No runtime logic exists in the header; it only exposes the function prototype behind an include guard.

## Dependencies
- Minimal direct dependencies; the function uses `char *` only, so the header avoids pulling in backend headers.
- The implementation lives in `run-rtl-passes.cc`.

## Integration Points
- Frontends that want to launch backend RTL work include this header instead of reaching into pass-manager internals directly.
- The narrow declaration preserves separation between frontend callers and the heavier backend include graph.

## Risks
- The header does not document ownership explicitly in code, so callers must know from convention or implementation that `initial_pass_name` will be freed.
- Because the interface is string-based, invalid pass names are a runtime concern handled elsewhere in the pass system, not by this header.

## Test/Build Signals
- Any declaration/definition mismatch is caught at compile or link time.
- Practical validation comes from code paths that exercise frontend-to-backend handoff.
