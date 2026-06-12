# Research: sources/gcc/gcc/json-diagnostic.cc

## Purpose

`json-diagnostic.cc` adapts GCC’s generic diagnostic machinery to JSON inputs. It converts parsed JSON location information into `location_t` ranges, assigns logical locations based on JSON Pointer structure, customizes text emission so diagnostics mention the relevant JSON object/array/value, and exposes convenience wrappers for emitting JSON-scoped errors, warnings, and notes.

## Important APIs/Data Structures

- `gcc_json_context` methods implemented here:
  - `make_location_for_point`
  - `make_location_for_range`
  These translate `json::location_map` coordinates into GCC physical locations.
- `emit_json_diagnostic` is the core helper. It accepts:
  - a `gcc_json_context`
  - diagnostic kind
  - a `json::value`
  - optional warning option id
  - format string and varargs
- `json_logical_location_manager` is a key adapter class implementing `diagnostics::logical_locations::manager` for JSON values.
  - It maps GCC logical-location keys to `json::value *`
  - It classifies values as object/array/property based on `json::value::get_kind`
  - It renders short and scoped names from JSON Pointer tokens
- `json_client_data_hooks` decorates existing diagnostic client hooks so the current logical location becomes the target `json::value`, and SARIF language is reported as `"json"`.
- `json_text_starter` customizes text diagnostics to print contextual lines such as “In JSON object ...” before the normal diagnostic prefix.
- Public wrappers:
  - `json_error`
  - `json_warning`
  - `json_note`

## Control Flow

- For a JSON diagnostic emission:
  1. Caller invokes `json_error`, `json_warning`, or `json_note`.
  2. The wrapper builds a `va_list` and forwards to `emit_json_diagnostic`.
  3. `emit_json_diagnostic` logs parameters, opens an `auto_diagnostic_group`, and obtains a physical source range from `gcc_json_context`.
  4. It constructs a `rich_location` from that range.
  5. It temporarily replaces `global_dc` client-data hooks with `json_client_data_hooks`, thereby making the current logical location the target JSON node.
  6. It temporarily overrides the text starter/finalizer so text output uses `json_text_starter` and the default finalizer.
  7. It calls `global_dc->diagnostic_impl(...)`.
  8. It restores the previous text hooks and client-data hooks before returning.
- `json_text_starter` itself:
  - looks up the current logical location from the sink context
  - converts it back to a `json::value`
  - if the value is not the root, prints a JSON-pointer-based context line
  - restores the standard prefix for the main diagnostic body

## Dependencies

- Direct dependencies show tight integration with GCC diagnostics internals:
  - `diagnostic.h`
  - `diagnostics/dumping.h`
  - `diagnostics/logging.h`
  - `diagnostics/logical-locations.h`
  - `diagnostics/client-data-hooks.h`
  - `diagnostics/text-sink.h`
  - `diagnostics/physical-location-maker.h`
- It also depends on JSON parsing/location infrastructure via `json-diagnostic.h` and `json-parsing.h` transitively.
- Rendering depends on pretty-printing support:
  - `pretty-print-markup.h`
  - `pretty-print-markup-json.h`
- Localization support comes from `intl.h` and `_()`.

## Integration Points

- The file bridges parsed JSON values into GCC’s global diagnostic context `global_dc`.
- It integrates physical locations from `line_table` with logical locations derived from JSON Pointer hierarchy.
- SARIF/exported diagnostic consumers are informed that the source language is JSON through the client-data hook decorator.
- It relies on caller-provided `gcc_json_context` and `json::value` objects, so parsing and location capture must already have happened elsewhere.

## Risks

- The implementation temporarily mutates global diagnostic state (`global_dc` hooks and text handlers); that is powerful but potentially fragile if diagnostics become reentrant or more concurrent.
- Logical-location keys are raw `json::value *` pointers wrapped in GCC keys, so pointer lifetime must remain valid through emission.
- `get_kind` treats unexpected JSON kinds as `gcc_unreachable()`, which is reasonable for closed enums but harsh if upstream JSON kinds evolve.
- Text customization depends on careful restoration of previous hooks; any early exit or future modification could leak altered diagnostic behavior into unrelated callers.
- Column adjustment is manual (`p.m_column + 1`), so off-by-one issues would directly affect user-facing locations.

## Test/Build Signals

- Logging instrumentation is present through `diagnostics::logging::log_function_params` and `auto_inc_depth`.
- The wrappers naturally separate behavioral tests:
  - errors and notes do not return a boolean
  - warnings preserve the underlying `diagnostic_impl` boolean result
- The distinction between root and non-root JSON values in `json_text_starter` is an obvious formatting test point.
- SARIF language tagging to `"json"` and logical-location naming from JSON Pointers are externally visible signals worth validating.
