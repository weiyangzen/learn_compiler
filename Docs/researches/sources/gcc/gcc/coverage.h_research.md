# Research: sources/gcc/gcc/coverage.h

## Purpose

`coverage.h` declares the public interface exported from `coverage.cc` for GCC's gcov and profile-count support. It exposes lifecycle hooks, checksum helpers, counter allocation/access helpers, and a small amount of profile-state introspection.

## Important APIs and Data Structures

- File/program lifecycle:
  - `coverage_init`
  - `coverage_finish`
  - `coverage_init_file`
  - `coverage_finish_file`
  - `coverage_remove_note_file`
- Per-function lifecycle:
  - `coverage_begin_function`
  - `coverage_end_function`
- Profile identity/checksum helpers:
  - `coverage_compute_cfg_checksum`
  - `coverage_compute_profile_id`
  - `coverage_compute_lineno_checksum`
- Counter plumbing:
  - `coverage_counter_alloc`
  - `tree_coverage_counter_ref`
  - `tree_coverage_counter_addr`
  - `get_coverage_counts`
- Miscellaneous:
  - `get_gcov_type`
  - `coverage_node_map_initialized_p`

There are no local structs here; the only included dependency is `gcov-io.h`, which provides gcov scalar types and constants needed by callers.

## Control Flow

This header contains declarations only. The control-flow contract it implies is lifecycle-oriented:

- Initialize coverage state with `coverage_init` and `coverage_init_file`.
- For each compiled function, compute checksums, begin coverage output, allocate/use counters, then end coverage output.
- Finalize file-level and program-level state with `coverage_finish_file` and `coverage_finish`.

The grouping of APIs makes that intended sequencing visible even without implementation details.

## Dependencies

- Includes `gcov-io.h`, exposing gcov types like `gcov_type`.
- Depends on forward declarations of `tree`, `function`, and `cgraph_node` being available from earlier GCC core headers in includers.
- Binds directly to implementations in `coverage.cc`.

## Integration Points

- Instrumentation and profiling passes use the counter allocation and counter-reference helpers to build trees referencing gcov arrays.
- Profile consumers use `get_coverage_counts` and the checksum/profile-id helpers to match compiled functions against `.gcda` contents.
- `coverage_node_map_initialized_p` is notable because it exposes a readiness check for the profile-id mapping used by callgraph-based profile lookup.

## Risks

- The API is stateful and order-sensitive, but the header cannot enforce call sequencing; misuse would only be caught in implementation behavior.
- Several declarations use forward-declared GCC internal types, so include-order and subsystem coupling matter.
- Because this is the public boundary for coverage support, signature or semantic drift affects multiple instrumentation and profile-use clients.

## Test/Build Signals

- Most validation is indirect through users of `coverage.cc`; a broad compiler build with coverage/profile options enabled is the primary signal.
- Missing forward declarations or type mismatches would cause immediate compile failures in many consumers.
- The lifecycle shape exposed here aligns well with integration tests that compile small inputs under gcov/PGO options and inspect emitted notes/data behavior.
