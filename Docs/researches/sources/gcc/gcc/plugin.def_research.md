# Research: sources/gcc/gcc/plugin.def

## Purpose
`plugin.def` is the single source of truth for GCC's built-in plugin event list. It is a macro-driven definition file, not normal C++ code, and is included by other compilation units to generate synchronized event enums and event-name tables.

## Important APIs/data structures
- The file is a sequence of `DEFEVENT(...)` invocations, one per built-in event.
- Key events include parser hooks (`PLUGIN_START_PARSE_FUNCTION`, `PLUGIN_FINISH_PARSE_FUNCTION`), pass-manager hooks (`PLUGIN_PASS_MANAGER_SETUP`, `PLUGIN_PASS_EXECUTION`, `PLUGIN_NEW_PASS`), translation-unit hooks (`PLUGIN_START_UNIT`, `PLUGIN_FINISH_UNIT`), GGC hooks, pragma/attribute hooks, and include-file observation (`PLUGIN_INCLUDE_FILE`).
- The trailing comment documents that `PLUGIN_EVENT_FIRST_DYNAMIC` is not listed here and is appended by consumers.

## Control flow
- There is no executable control flow in this file.
- Its operational effect comes from inclusion sites:
  - [`plugin.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/plugin.h) includes it with `#define DEFEVENT(NAME) NAME,` to create `enum plugin_event`.
  - [`plugin.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/plugin.cc) includes it with `#define DEFEVENT(NAME) "NAME",` to create the parallel event-name string table.
- The comment at the end establishes a manual maintenance rule: if a new hard-coded event is added here, `plugin.cc` must also be updated in `register_callback` and `invoke_plugin_callbacks_full`.

## Dependencies
- Depends on the includer defining `DEFEVENT`.
- Indirectly coupled to `plugin.h` and `plugin.cc`, which interpret the same event list differently.

## Integration points
- Defines the ABI-visible numbering and naming of built-in plugin events through inclusion in `plugin.h`.
- Defines user-visible event-name strings through inclusion in `plugin.cc`.
- Serves as the boundary between fixed built-in events and dynamically allocated runtime events.

## Risks
- Ordering is semantically significant. Reordering existing entries would renumber the enum and break any code that assumes stable built-in event ids.
- Adding an event here without updating the switch logic in `plugin.cc` would leave registration and dispatch out of sync.
- Because this is a macro include file, syntax errors or accidental direct compilation would be confusing; its correctness depends on disciplined include usage.

## Test/build signals
- The main build signal is compile-time expansion in multiple consumers. If `DEFEVENT` usage drifts, enum/string generation will fail or diverge.
- Runtime signal is visible through `plugin_event_name` and callback dispatch in `plugin.cc`.
- No direct tests or build rules live here; correctness is inferred from the behavior of consumers.
