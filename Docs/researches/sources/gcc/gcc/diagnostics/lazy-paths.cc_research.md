# Research: sources/gcc/gcc/diagnostics/lazy-paths.cc

## Purpose
`lazy-paths.cc` implements deferred construction for diagnostic execution paths. It allows expensive path generation to be postponed until a diagnostic is actually emitted, which avoids unnecessary analysis work for suppressed warnings.

## Important APIs/Data Structures
- `paths::lazy_path` overrides the `paths::path` virtual interface and keeps a mutable `std::unique_ptr<path> m_inner_path`.
- `lazily_generate_path` is the core helper that calls the subclass hook `make_inner_path` exactly when path data is first needed.
- The selftest-only `test_lazy_path` demonstrates a concrete subclass that creates a `paths::selftest::test_path` on demand.
- The selftest helper `all_warnings_disabled` supplies an `option_id_manager` that disables all nonzero warning options.

## Control Flow
Every public `path` query (`num_events`, `get_event`, `num_threads`, `get_thread`, `same_function_p`) begins by calling `lazily_generate_path`. That helper checks `m_inner_path`, invokes `make_inner_path` if needed, and asserts non-null afterward. The selftests verify two paths through the design: when a warning is disabled, the diagnostic context suppresses emission and the lazy path remains ungenerated; when an error is emitted, path formatting forces generation and subsequent path printing behaves like a normal concrete path.

## Dependencies
- `diagnostics/lazy-paths.h` and the generic `diagnostics/paths.h` path API.
- `diagnostics/text-sink.h` for path printing in selftests.
- Selftest support, including selftest contexts and synthetic path/logical-location managers.

## Integration Points
This file integrates with `rich_location::set_path` and any sink that consults `diagnostic.m_richloc->get_path()`. Its main value is upstream of sink formatting: option classification can suppress diagnostics before path generation cost is incurred.

## Risks
- Subclasses must ensure `make_inner_path` is deterministic and returns a fully initialized path on first call.
- `lazily_generate_path` is mutable and not thread-safe by itself.
- Any diagnostic code that peeks at the path for side effects will force generation earlier than intended.

## Test/Build Signals
`lazy_paths_cc_tests` verifies both the lazy/no-emission path and the forced-generation/emission path, plus basic correctness of the generated events. Successful builds also confirm that the lazy wrapper still satisfies the full `paths::path` interface expected by sinks.
