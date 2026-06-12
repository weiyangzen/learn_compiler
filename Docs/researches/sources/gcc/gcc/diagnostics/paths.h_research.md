# Research: sources/gcc/gcc/diagnostics/paths.h

## Purpose
`paths.h` defines the abstract model for compiler-generated execution paths attached to diagnostics. The model captures ordered events, optional thread information, logical locations, and semantic tags that later printers can turn into inline path text or SARIF code flows.

## Important APIs/Data Structures
- `event`: core abstract event interface with location, stack depth, description printing, logical location lookup, semantic `meaning`, thread id, optional SARIF properties, and optional state-graph generation.
- `event::verb`, `event::noun`, `event::property`, and `event::meaning`: encode standardized event semantics intended to map onto SARIF `threadFlowLocation.kinds`.
- `thread`: abstract naming interface for execution threads.
- `path`: abstract container for events and threads, plus topology queries `same_function_p`, `interprocedural_p`, and `multithreaded_p`.
- `logical_locations::manager` reference held by `path`: gives path consumers access to the logical-location namespace used by events.
- `debug(diagnostics::paths::path *)`: external helper for printing a path through the normal diagnostic machinery.

## Control Flow
- Consumers iterate through `path::num_events()` and `get_event()` to render a path.
- Thread-aware renderers first inspect `num_threads()` and `get_thread(thread_id_t)`.
- Event descriptions are emitted polymorphically through `print_desc`, while semantic export flows through `get_meaning`, `get_thread_id`, and the SARIF hook methods.
- Header-visible flow logic is minimal; `interprocedural_p()` and the private `get_first_event_in_a_function()` are implemented in `paths.cc`, while `multithreaded_p()` is declared here but not implemented in this subset.

## Dependencies
- Includes `diagnostic.h`, `diagnostics/event-id.h`, and `diagnostics/logical-locations.h`.
- Forward declares SARIF and graph types so path events can participate in richer machine-readable outputs without forcing full definitions into every includer.

## Integration Points
- `rich_location` can attach a `path`, allowing any diagnostic sink to render it.
- SARIF generation consumes `event::meaning`, `get_thread_id`, `get_logical_location`, and `maybe_add_sarif_properties`.
- Selftest scaffolding in `selftest-paths.h/.cc` provides concrete implementations specialized for testing this abstraction layer.

## Risks
- The interface is intentionally broad; subclasses must keep physical location, logical location, stack depth, thread id, and message text mutually consistent.
- The header exposes hooks for SARIF and state graphs, so partial subclass implementations can degrade machine-readable output without affecting text output.
- `multithreaded_p()` being only declared in this subset is a signal that some behavior is defined elsewhere and cannot be verified from these files alone.

## Test/Build Signals
- The design is test-oriented: the header explicitly points to concrete subclasses used in selftests.
- Virtual interfaces and forward declarations keep compile-time coupling lower, but also move correctness checks into runtime assertions and selftests.
