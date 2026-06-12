# Research: sources/gcc/gcc/pretty-print.h

## Purpose
This header defines GCC's public, language-independent pretty-printing interface. It exposes the printer state object, formatting entry points, wrapping/prefix controls, token-printer and postprocessor hooks, and the convenience macros used throughout diagnostics code.

## Important APIs/Data Structures
- `struct text_info`: format-string invocation state, including `va_list`, `%m` support, optional side data, and optional `rich_location`.
- `enum diagnostic_prefixing_rule_t`: controls whether prefixes appear once, never, or on every line.
- `class output_buffer`: owns formatted/chunk obstacks, active obstack selection, current formatted-chunk stack, output stream, and line-length accounting.
- `enum pp_padding` and `struct pp_wrapping_mode_t`: model spacing and wrapping state.
- Hook types:
  - `printer_fn`: client formatter callback for language-specific `%` specifiers.
  - `class format_postprocessor`: phase-2/phase-3 bridge for deferred client logic.
  - `class token_printer`: final structured-token renderer override.
- `class pretty_printer`: the central facade with output stream selection, prefix management, formatting, spacing, wrapping, URL support, and cloning.
- Inline accessors and helpers such as `pp_buffer`, `pp_line_cutoff`, `pp_prefixing_rule`, `pp_format`, `pp_begin_url`, `pp_end_url`, and `pp_set_verbatim_wrapping`.
- Convenience macros like `pp_space`, `pp_comma`, `pp_identifier`, `pp_decimal_int`, `pp_pointer`, and `pp_vrange`.

## Control Flow
The header sets up the contract used by the implementation in `pretty-print.cc`. Callers typically build a `text_info` implicitly through `pp_printf`/`pp_verbatim`, or explicitly when they need deeper control. `pretty_printer::format` is the logical entry point for the formatting pipeline, and `pp_output_formatted_text` finalizes and emits the accumulated token stream.

For ordinary callers, the flow is:
1. Configure a `pretty_printer` (stream, prefix, wrapping, colors, URL mode, hooks).
2. Invoke formatting helpers such as `pp_printf`, `pp_string`, or `pp_character`.
3. Optionally flush or read the formatted buffer via `pp_formatted_text`.

For advanced clients, the header exposes enough surface area to intercept either format decoding (`printer_fn`) or final token emission (`token_printer`).

## Dependencies
- Includes `obstack.h`, `rich-location.h`, and `diagnostics/url.h`.
- Forward-declares `pp_formatted_chunks`, `pp_token_list`, `urlifier`, and `pp_markup::context` to keep the public interface lighter than the full implementation.
- References GCC scalar and wide-integer facilities in the helper macros and inline overloads.

## Integration Points
- Used broadly by GCC diagnostics, dumpers, and front ends.
- `printer_fn` is the main front-end extension point for custom format codes.
- `format_postprocessor` supports clients such as the C++ frontend that need cross-token postprocessing.
- `token_printer` enables alternate output backends that want structured tokens rather than flattened strings.
- URL support (`set_url_format`, `begin_url`, `end_url`) integrates with diagnostic hyperlink emission.

## Risks
- The header exposes many inline state accessors, so downstream code can couple tightly to printer internals even though comments frame the type as abstract.
- Hook contracts are subtle: custom format decoders must advance `text_info::m_format_spec` correctly and keep `va_arg` consumption synchronized with the formatter grammar.
- Because the same `pretty_printer` carries both formatting state and output buffering state, reentrancy and nested usage patterns can be fragile if callers do not follow the intended pipeline.

## Test/Build Signals
- The header contains compile-time signals rather than direct tests: deleted copy/move operations on `output_buffer`, virtual interfaces for extension points, and `ATTRIBUTE_GCC_PPDIAG` annotations on `pp_printf`-style entry points.
- Runtime behavior declared here is covered by the implementation selftests in `pretty-print.cc` and `pretty-print-token-buffer.cc`.
