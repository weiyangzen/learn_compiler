# Research: sources/gcc/gcc/diagnostics/paths.cc

## Purpose
`paths.cc` provides the non-inline behavior behind the diagnostic path abstractions declared in `paths.h`. It turns event semantics into printable and SARIF-oriented strings, supplies default event behavior, and implements path-level queries used by downstream renderers.

## Important APIs/Data Structures
- `diagnostics::paths::event::meaning`: maps `verb`, `noun`, and `property` enums to printable/SARIF-compatible strings through `dump_to_pp`, `maybe_get_verb_str`, `maybe_get_noun_str`, and `maybe_get_property_str`.
- `event::get_desc(pretty_printer&)`: clones a reference printer, disables color, and captures the event description as `label_text`.
- `event::maybe_make_diagnostic_state_graph(bool)`: default hook returning `nullptr`, signaling that most events do not attach a state graph unless a subclass overrides it.
- `path::get_first_event_in_a_function` and `path::interprocedural_p`: helper/query pair for determining whether a path crosses function or stack-depth boundaries.
- `debug(path *)`: emits a synthetic `inform` diagnostic carrying a path for debugging.

## Control Flow
- Meaning rendering is table-driven through `switch` statements; unexpected enum values go through `gcc_unreachable()`.
- `interprocedural_p()` first skips leading events that are outside any function, then compares later events against the first in-function event using both `same_function_p` and stack depth.
- `get_desc()` routes `print_desc` output through a temporary pretty-printer instance so path descriptions can be reused without terminal formatting.
- `debug()` wraps a `path` inside a `rich_location` and relies on the normal diagnostic pipeline to render it.

## Dependencies
- Includes `diagnostics/paths.h` for the abstract interfaces and `diagnostics/state-graphs.h` for the graph return type.
- Uses GCC diagnostic runtime facilities such as `pretty_printer`, `label_text`, `rich_location`, `inform`, `line_table`, and `gcc_unreachable`.

## Integration Points
- Text sinks and SARIF sinks consume `event::meaning` strings and `path::interprocedural_p()` results when formatting execution traces.
- Concrete path/event implementations, such as the selftest ones in `selftest-paths.cc`, inherit the defaults defined here.
- The `debug(path *)` helper is a direct bridge into the normal diagnostics emission stack.

## Risks
- `interprocedural_p()` depends on `same_function_p()` and `get_stack_depth()` from subclasses; inconsistent subclass behavior can misclassify paths.
- Enum-to-string switches are intentionally exhaustive; adding new enum values requires updating this file or it will trip `gcc_unreachable()`.
- The default state-graph hook silently drops graph output unless subclasses override it.

## Test/Build Signals
- No standalone tests live in this file, but it is exercised indirectly by selftest path implementations in `selftest-paths.cc`.
- Debug-only and assertion-heavy behavior (`gcc_unreachable`) suggests failures are expected to surface during checked builds.
