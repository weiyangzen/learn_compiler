# Research: sources/gcc/gcc/pretty-print-markup-json.h

## Purpose
`pretty-print-markup-json.h` adds a tiny JSON-specific markup element for the pretty-printer pipeline. Its role is to render a `json::value`’s JSON Pointer in quoted form using the structured markup API rather than emitting ad hoc text.

## Important APIs/Data Structures
- `pp_markup::quoted_json_pointer`: a `pp_element` subclass that stores `const json::value &m_js_val`.
- `add_to_phase_2(context &ctxt)`: emits `begin_quote`, delegates pointer rendering to `m_js_val.print_pointer(&ctxt.m_pp)`, then emits `end_quote`.

## Control Flow
- The class participates only in pretty-printer phase 2 formatting, where `%e`-style polymorphic elements inject structured content into a token stream.
- Runtime behavior is linear: open quote token, print pointer text into the pretty-printer, close quote token.

## Dependencies
- Includes `pretty-print-markup.h`.
- Depends on the existence of `json::value` with a `print_pointer(pretty_printer *)` method.
- Uses the shared markup `context` API for quote handling.

## Integration Points
- Fits into the same `pp_element` ecosystem used by the general markup API, so callers can pass JSON pointers through standard formatting rather than special-case JSON rendering.
- By using markup quotes instead of raw characters, it composes with token-based output backends and any downstream URLification or formatting policies tied to quotes.

## Risks
- The class stores a reference, so the referenced `json::value` must outlive formatting.
- The header is small but tightly coupled to the JSON subsystem’s `print_pointer` contract; any interface change there breaks this adapter.

## Test/Build Signals
- There are no local tests or assertions in the header.
- Successful build requires both the markup base types and the JSON value interface to be visible in includers.
- Its narrow scope makes integration tests of JSON-related diagnostics the likely practical signal.
