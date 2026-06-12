# Research: sources/gcc/gcc/simple-diagnostic-path.h

## Purpose
This header declares concrete implementations of GCC diagnostic path abstractions using `tree`-based logical locations and simple vector-backed storage for threads and events.

## Important APIs/data structures
- `simple_diagnostic_event`: subclass of `diagnostics::paths::event` with location, function decl, stack depth, formatted description, connectivity flag, and thread id.
- `simple_diagnostic_thread`: subclass of `diagnostics::paths::thread` that returns a borrowed display name.
- `simple_diagnostic_path`: subclass of `diagnostics::paths::path` owning `auto_delete_vec<simple_diagnostic_thread>` and `auto_delete_vec<simple_diagnostic_event>`.
- Key methods: `num_events`, `get_event`, `num_threads`, `get_thread`, `same_function_p`, `add_thread`, `add_event`, `add_thread_event`, `connect_to_next_event`, `disable_event_localization`.

## Control flow
- Consumers construct a `simple_diagnostic_path` with a logical-location manager and a pretty-printer used for event formatting.
- Events are appended sequentially, optionally associated with explicit threads, and can be marked as visually connected to the next event.
- Rendering logic later queries the virtual interface methods rather than accessing vectors directly.

## Dependencies
- Includes `diagnostics/paths.h` and `tree-logical-location.h`.
- Depends on GCC `tree`, `location_t`, `pretty_printer`, `label_text`, and auto-delete vector infrastructure being available.

## Integration points
- Serves as a convenient concrete path object for diagnostics, static analysis, or tests that want to emit event traces tied to functions.
- Uses `tree_logical_location_manager::key_from_tree` so logical-location rendering remains consistent with other tree-based diagnostics.
- Its API lines up directly with generic diagnostic consumers expecting the `diagnostics::paths::path` interface.

## Risks
- Stores raw C strings for thread names and duplicated formatted event strings, so ownership conventions must remain clear.
- `same_function_p` compares raw `tree` pointers, which is efficient but assumes canonical function declarations.
- Disabling localization is useful for tests but can hide real user-facing translation issues if overused.

## Test/build signals
- Declares a concrete path type that is exercised by selftests in the corresponding `.cc` file.
- The presence of formatting and threading APIs indicates this is intended for rich diagnostic presentation, not just internal bookkeeping.
