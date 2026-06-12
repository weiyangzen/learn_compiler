# Research: sources/gcc/gcc/pretty-print-markup.h

## Purpose
`pretty-print-markup.h` defines the structured-markup layer used by GCC pretty-print formatting for `%e`-style custom elements. It provides a context object that can emit semantic tokens such as quotes, highlight colors, URLs, and event ids, plus base element types that formatters can subclass.

## Important APIs/Data Structures
- `pp_markup::context`: wraps a `pretty_printer`, its `output_buffer`, a shared `quoted` state flag, and an optional `pp_token_list` for formatted output.
- Context operations:
  - `begin_quote` / `end_quote`
  - `begin_highlight_color` / `end_highlight_color`
  - `begin_url` / `end_url`
  - `add_event_id`
  - `push_back_any_text`
- `pp_markup::element`: abstract base class with virtual `add_to_phase_2(context &ctxt)`.
- `pp_markup::comma_separated_quoted_strings`: concrete formatter for a vector of strings.
- `pp_element_quoted_string`: standalone `pp_element` subclass that prints one quoted string, optionally wrapped in a highlight color.

## Control Flow
- Callers create concrete `pp_markup::element` objects and hand them to the pretty-printer formatting machinery.
- During phase 2 formatting, the framework invokes `add_to_phase_2`, and implementations use `context` methods to emit structured tokens rather than raw punctuation.
- `pp_element_quoted_string` shows the intended pattern clearly: open quote, optionally start color, print text, end color if needed, then close quote.

## Dependencies
- Includes `diagnostics/color.h`.
- Depends on `pretty_printer`, `output_buffer`, `pp_token_list`, and `pp_element` declarations from the surrounding pretty-print framework.
- Uses `auto_vec<const char *>` in `comma_separated_quoted_strings`.

## Integration Points
- Designed specifically for `%e` handling in `pp_format`, isolating the non-typesafe variadic formatting boundary into typed element objects.
- Bridges human-facing formatting concerns with the tokenized internals defined in `pretty-print-format-impl.h`.
- Supports richer consumers such as diagnostics, colored terminal output, event-path rendering, and output formats that preserve structure beyond plain text.

## Risks
- `context` keeps references into mutable pretty-printer state, so misuse can desynchronize quote state or token buffering.
- Structured output correctness depends on balanced begin/end calls; mistakes would surface as malformed color, URL, or quote markup rather than obvious compile errors.
- The abstractions are lightweight and mostly inline, so behavioral regressions can spread widely across diagnostics with little local isolation.

## Test/Build Signals
- The header is new-style structured formatting code with no local selftests; practical verification depends on pretty-printer and diagnostic output behavior.
- Inline implementations like `pp_element_quoted_string::add_to_phase_2` provide a direct compile-time signal that derived elements must target phase 2 token construction.
- Include guards and minimal dependencies keep it easy to include broadly, increasing the value of whole-project build coverage.
