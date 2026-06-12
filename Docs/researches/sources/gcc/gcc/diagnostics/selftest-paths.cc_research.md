# Research: sources/gcc/gcc/diagnostics/selftest-paths.cc

## Purpose
`selftest-paths.cc` implements concrete `paths::event`, `paths::thread`, and `paths::path` types for diagnostics selftests. It provides a lightweight path model that can generate realistic event descriptions and call/return structure without depending on GCC front-end trees.

## Important APIs/Data Structures
- `paths::selftest::test_path`: concrete `path` backed by `auto_delete_vec<test_event>` and `auto_delete_vec<test_thread>`.
- `test_event`: stores location, logical location, stack depth, preformatted description text, connection-to-next flag, and thread id.
- `test_thread`: stores a human-readable thread name.
- Event creation helpers: `add_event`, `add_thread_event`, `add_entry`, `add_return`, and `add_call`.
- `connect_to_next_event()`: marks the latest event as linked to the next event.

## Control Flow
- Construction initializes the base `path` with a selftest logical-location manager and creates a default `"main"` thread.
- `add_event` and `add_thread_event` format text with the supplied pretty-printer, build a `test_event`, push it into `m_events`, then clear the printer buffer.
- `same_function_p` compares logical-location keys directly, making function identity a logical-location property.
- `add_call` emits two events in sequence: a caller-side call event and an entry event at incremented stack depth.
- `test_event` owns a duplicated description string and frees it in the destructor.

## Dependencies
- Includes `version.h` and the paired header.
- Relies on `pretty_printer`, `text_info`, `rich_location`, and the selftest logical-location manager.

## Integration Points
- Supplies a concrete path implementation for testing text and SARIF path consumers defined elsewhere in this diagnostics subset.
- Uses `logical_location_from_funcname` from `selftest-logical-locations.cc` to keep function identity stable across events.

## Risks
- Description formatting goes through a shared pretty-printer passed into the path; misuse or concurrent reuse could contaminate buffers in tests.
- Event ids are implicit vector indices, so test code that mutates event ordering would invalidate assumptions.
- The implementation is intentionally minimal and does not model richer event meanings or state graphs.

## Test/Build Signals
- Entire file is `CHECKING_P`-guarded and intended as test infrastructure.
- The implementation is rich in simple, deterministic helpers, which makes it suitable for exact-output selftests.
