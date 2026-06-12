# Research: sources/gcc/gcc/collect-utils.h

## Purpose
`collect-utils.h` defines the shared execution/cleanup contract for collect-style GCC tools. It exposes the subprocess helpers implemented in `collect-utils.cc`, the global verbosity/temp-file flags they consult, and the small set of tool-owned hooks that callers must provide.

## Important APIs/data structures
- Process helpers: `collect_execute`, `collect_wait`, `do_wait`, and `fork_execute`.
- Signal/cleanup helpers: `fatal_signal`, `setup_signals`, and `utils_cleanup`.
- Logging helper: `notice`.
- Shared global state: `debug`, `verbose`, `save_temps`, and `dumppfx`.
- Required tool-provided hooks: `tool_name`, `tool_cleanup(bool)`, and `maybe_unlink(const char *)`.

## Control flow
- The header itself is declarative, but it establishes the expected call sequence:
  - tool initializes globals;
  - tool installs handlers with `setup_signals()`;
  - tool launches subprocesses via `collect_execute`/`fork_execute`;
  - cleanup funnels back through `utils_cleanup`, which in turn calls the tool's `tool_cleanup(bool)`.
- `collect_execute`/`collect_wait` form the split-phase API for callers that need direct access to the running `pex_obj`, while `fork_execute` is the immediate-run convenience path.

## Dependencies
- The interface depends on `struct pex_obj` from GCC's process-execution layer.
- The `notice` prototype carries GCC-style `printf` format attributes.
- Callers must be in a GCC build environment where the external cleanup/logging hooks are meaningful.

## Integration points
- `collect2.cc` includes this header and satisfies the required hook contract.
- Other GCC helper tools can reuse the same utility implementation by including this header and defining the required globals/hooks.
- The shared globals here are how higher-level tools communicate policy decisions such as verbosity and temp preservation to the implementation file.

## Risks
- The header exposes mutable globals rather than an explicit context object, so multiple consumers in one process would interfere with each other.
- The contract is only partially encoded in types; forgetting to define `tool_cleanup` or `maybe_unlink` becomes a link-time failure rather than a clearer compile-time abstraction error.
- Because cleanup is callback-driven, semantic mismatches between tool expectations and `collect-utils.cc` behavior can cause temp-file leaks or over-deletion.

## Test/build signals
- Successful linkage against `collect-utils.cc` is the primary build signal that the required hook contract is satisfied.
- Integration tests should cover both the split-phase and convenience execution APIs, since both are part of the declared surface.
- Changes to the global flags or hook signatures would ripple directly into `collect2` and similar tools, making this header a high-impact compatibility point.
