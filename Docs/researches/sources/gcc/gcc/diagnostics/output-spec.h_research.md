# Research: sources/gcc/gcc/diagnostics/output-spec.h

## Purpose
`output-spec.h` declares the public parsing/configuration framework used to turn output-spec DSL strings into diagnostics sinks.

## Important APIs/Data Structures
- `key_handler` is the extensibility point for scheme-specific and client-specific keys, with `result` values `ok`, `unrecognized`, and `malformed_value` plus helper parsers for booleans/enums.
- `scheme_handler` extends `key_handler` with a scheme name and `make_sink` factory method.
- `context` encapsulates one parse request, exposing error-reporting hooks, base-filename access, output-file opening, key dispatch, and affected line maps.
- `dc_spec_context` is a concrete adapter that reports parse errors through a `diagnostics::context` and source location.

## Control Flow
Callers subclass or instantiate a suitable `context`, then call `parse_and_make_sink`. During parsing, `handle_kv` routes each key first to the scheme handler and then optionally to client keys. `dc_spec_context` wraps that process so command-line parsing errors become ordinary grouped diagnostics at a specific control location.

## Dependencies
The header depends on the generic sink abstraction, `output_file`, and diagnostics context/line-map declarations used by `dc_spec_context`.

## Integration Points
This interface is used by `output-spec.cc` for built-in schemes and by clients that want to add custom keys without replacing the whole parser. The `dc_spec_context` bridge is specifically for integrating parser failures into normal diagnostics emission.

## Risks
- `context` stores borrowed pointers for client keys and line maps, so lifetime management stays with the caller.
- The virtual interface requires subclasses to supply both base-filename logic and error-reporting behavior, which makes incomplete adapters easy to get wrong.
- `key_handler` results must be propagated carefully; swallowing `malformed_value` would produce confusing fallback errors.

## Test/Build Signals
The implementation selftests in `output-spec.cc` validate the main contract. Successful builds also confirm that diagnostics contexts, rich locations, and sinks still provide the APIs used by `dc_spec_context` and scheme handlers.
