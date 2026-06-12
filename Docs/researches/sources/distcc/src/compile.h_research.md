# Research: sources/distcc/src/compile.h

## Purpose
`compile.h` exposes the client-side compilation orchestration entry points and a small set of helper/testing hooks from `compile.c`.

## Important APIs/Data Structures
- `dcc_compile_remote(...)`: declaration for the remote-execution helper implemented elsewhere.
- `dcc_build_somewhere_timed(...)`: public client entry point used by `distcc.c`.
- `dcc_fresh_dependency_exists(...)`: exported mainly for testing the discrepancy-suppression logic.
- `dcc_discrepancy_filename(...)`: helper for locating the pump discrepancy counter.
- Global `dcc_scan_includes`: enables include-scanning-only behavior.

## Control Flow
The header itself has no executable flow; it defines the boundary between the CLI front end, the remote-execution layer, and the client-side scheduler/orchestrator.

## Dependencies
It depends on `pid_t`, `time_t`, and `struct dcc_hostdef` being known to consumers. That dependency is implicit and satisfied by distcc's broader include graph.

## Integration Points
`distcc.c` uses `dcc_build_somewhere_timed()`. Remote-execution code consumes the `dcc_compile_remote()` declaration, and tests or adjacent modules can call the dependency/discrepancy helpers.

## Risks
The header exports a global feature flag (`dcc_scan_includes`) and a fairly large remote-compile signature, so callers need to preserve argument and ownership conventions carefully. The testing helper declaration contains a typo in the parameter name (`exlude_pat`), harmless to C but a sign that this interface is minimally polished.

## Test/Build Signals
Build success of client and remote modules is the main signal. Functional confidence comes from integration tests that drive the exported orchestration path rather than unit-testing the header directly.
