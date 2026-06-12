# Research: sources/gcc/gcc/diagnostics/output-spec.cc

## Purpose
`output-spec.cc` implements the DSL behind `-fdiagnostics-add-output=` and `-fdiagnostics-set-output=`. It parses strings of the form `scheme[:key=value[,key=value...]]`, validates keys and values, and constructs the corresponding diagnostics sink.

## Important APIs/Data Structures
- `scheme_name_and_params` is the stage-1 parsed representation containing a scheme name and raw string key/value pairs.
- `output_factory` owns the built-in scheme handlers and constructs sinks.
- `key_handler` provides reusable parsing helpers for booleans and enums.
- Concrete built-in scheme handlers are `text_scheme_handler`, `sarif_scheme_handler`, and `html_scheme_handler`.
- `context` centralizes error reporting, client key handling, output-file opening, and access to option/spec metadata.
- Selftest scaffolding (`parser_test`, `test_key_handler`) exercises parser and client-key behavior.

## Control Flow
`context::parse_and_make_sink` first calls the local `parse` helper, which splits the spec on the first colon, then walks comma-separated `KEY=VALUE` pairs while producing precise diagnostics for malformed fragments. If parsing succeeds, `output_factory::make_sink` resolves the scheme name, iterates through raw key/value pairs, and dispatches each through `context::handle_kv`. That function first offers the key to the scheme handler, then to optional client-specific keys, and reports an unknown-key error if neither recognizes it.

Each concrete scheme handler accumulates state during key handling and later constructs a sink in `make_sink`. The text handler configures color and nesting flags on a `text_sink`. The SARIF handler validates filename/serialization/version/state-graph options and either opens an explicit file or derives a default output via `open_sarif_output_file`. The HTML handler similarly validates `css`, `javascript`, graph-related toggles, and file selection before creating the HTML sink.

## Dependencies
- Diagnostics sink factories for text, SARIF, and HTML.
- Pretty-printer markup helpers for nice error messages.
- `output-spec.h` for the public interface and `output-file.h` for explicit file opening.
- Selftest diagnostics contexts.

## Integration Points
This file is the central configuration bridge from command-line output specs to actual sink instances. It also supports client-defined keys via `context::m_client_keys`, allowing embedders like libgdiagnostics to extend the DSL without modifying the built-in schemes.

## Risks
- Parsing is intentionally simple and does not support escaping, so commas/equals signs inside values are not representable.
- Scheme handlers are stateful objects created per parse; adding shared/global state would complicate reuse.
- Error messages include the raw spec and option name, so malformed specs can cascade into user-facing diagnostics from deep inside sink creation.
- Default output-file derivation depends on `get_base_filename`; missing base names become hard errors for file-based schemes.

## Test/Build Signals
`output_spec_cc_tests` covers basic parsing, malformed-spec diagnostics, and client-key delegation. Build success also verifies that all registered scheme handlers still match the sink factory APIs they invoke.
