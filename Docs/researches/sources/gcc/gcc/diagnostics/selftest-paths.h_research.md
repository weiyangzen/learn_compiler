# Research: sources/gcc/gcc/diagnostics/selftest-paths.h

## Purpose
`selftest-paths.h` declares the concrete selftest path model used to exercise the abstract execution-path API from `paths.h`. It is designed to be independent of GCC `tree` data structures while still exposing enough behavior for path rendering tests.

## Important APIs/Data Structures
- `test_event`: `event` subclass carrying location, logical location, stack depth, text description, link-to-next flag, and thread id.
- `test_thread`: `thread` subclass that returns a borrowed thread name.
- `test_path`: `path` subclass with thread/event storage plus helpers for building synthetic paths.
- Builders: `add_thread`, `add_event`, `add_thread_event`, `add_entry`, `add_return`, `add_call`, and `connect_to_next_event`.
- `logical_location_from_funcname`: private adapter into the selftest logical-location manager.

## Control Flow
- The header exposes one default thread model and a push-based event-building API.
- Call/return helper methods are intended to encode interprocedural structure by controlling stack depth and descriptions.
- Most behavioral logic is implemented in `selftest-paths.cc`, but the overridden accessors show that consumers retrieve path state entirely through the abstract `paths.h` interface.

## Dependencies
- Includes `diagnostics/paths.h` and `diagnostics/selftest-logical-locations.h`.
- Exists only under `#if CHECKING_P`.

## Integration Points
- Bridges selftest logical-location management with the production path abstraction.
- Gives path-formatting code, including SARIF code-flow generation, a concrete test subject without front-end dependencies.

## Risks
- The header stores descriptions as formatted text, not localization keys, so tests validate formatting behavior but not translation behavior.
- Thread ids are plain path-level identifiers; callers must keep them consistent with `m_threads`.
- The simplified model may not catch bugs tied to richer event meanings, real source locations, or nontrivial logical-location hierarchies.

## Test/Build Signals
- This file is pure selftest scaffolding and disappears from production builds.
- `ATTRIBUTE_GCC_DIAG` on event builders preserves compile-time checking of formatted test strings.
