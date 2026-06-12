# Research: sources/gcc/gcc/gcov-counter.def

## Purpose
`gcov-counter.def` is the canonical X-macro list of gcov counter kinds. It centralizes the set of supported profiling counters so multiple compilation units can derive enums, names, and merge-function bindings from one ordered definition source.

## Important APIs/Data Structures
- The file expects a caller-defined macro:
  `DEF_GCOV_COUNTER(COUNTER, NAME, FN_TYPE)`.
- Each invocation contributes:
  - a symbolic counter ID such as `GCOV_COUNTER_ARCS` or `GCOV_COUNTER_CONDS`
  - a persistent on-disk/user-visible name such as `"arcs"` or `"average"`
  - a merge-function suffix such as `_add`, `_topn`, `_ior`, or `_time_profile`
- The defined counters are:
  `ARCS`, `V_INTERVAL`, `V_POW2`, `V_TOPN`, `V_INDIR`, `AVERAGE`, `IOR`, `TIME_PROFILER`, `CONDS`, and `PATHS`.

## Control Flow
There is no runtime control flow in this file. The control flow is preprocessor-driven: includers define `DEF_GCOV_COUNTER`, include the file, and receive a generated enum, string table, or merge-function table in exactly this order.

## Dependencies
The file has no direct includes. Its only dependency is that includers define `DEF_GCOV_COUNTER` with the expected three-argument signature.

## Integration Points
- `gcov-io.h` includes it to generate the `GCOV_COUNTER_*` enum and derive counter-count constants.
- `gcov-dump.cc` includes it to build the human-readable `counter_names` table.
- Merge/runtime code can include it to bind a counter kind to the appropriate `__gcov_merge*` handler family via `FN_TYPE`.
- The ordering is explicitly tied to value profiling expectations in surrounding code.

## Risks
- Counter order is semantically significant. `gcov-io.h` documents that value-profiling counters must stay consecutive and aligned with `value-prof.h` history types.
- Adding, removing, or reordering entries changes enum values, tag mapping, and tool expectations simultaneously.
- The `PATHS` counter currently uses the visible name `"ior"`, which is easy to misread as a copy/paste artifact if downstream code assumes the name mirrors the enum identifier.

## Test/Build Signals
- A bad macro signature or malformed entry will fail at compile time in every includer.
- Runtime/profile-format compatibility depends on stable ordering and consistent expansion across compiler, tools, and runtime.
- Any change here should trigger format-aware tests for gcov dumping, merging, and counter-name presentation.
