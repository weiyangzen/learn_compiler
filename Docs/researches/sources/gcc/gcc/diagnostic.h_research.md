# Research: sources/gcc/gcc/diagnostic.h

## Purpose
`diagnostic.h` is the broader language-independent diagnostics interface for GCC. It layers inline helpers, macros, and selected declarations on top of `diagnostic-core.h`, exposing direct access to `diagnostics::context`, `diagnostic_info`, and source-locus rendering helpers.

## Important APIs/data structures
- Global context exposure:
  - `extern diagnostics::context *global_dc`
  - counter macros `errorcount`, `warningcount`, `werrorcount`, `sorrycount`
- Policy/helper macros:
  - `diagnostic_context_auxiliary_data`
  - `diagnostic_info_auxiliary_data`
  - `diagnostic_report_warnings_p`
- Inline wrappers around `diagnostics::context` methods:
  - initialization/finish: `diagnostic_initialize`, `diagnostic_color_init`, `diagnostic_urls_init`, `diagnostic_finish`
  - source rendering: `diagnostic_show_locus`, `diagnostic_show_locus_as_html`
  - input setup: `diagnostic_initialize_input_context`
  - classification/state stack: `diagnostic_classify_diagnostic`, `diagnostic_push_diagnostics`, `diagnostic_pop_diagnostics`
  - generic reporting: `diagnostic_report_diagnostic`
- Diagnostic-info utilities:
  - `diagnostic_set_option_id`
  - `diagnostic_location`
  - `diagnostic_num_locations`
  - `diagnostic_expand_location`
  - `diagnostic_same_line`
- Other declarations:
  - `diagnostic_set_info`, `diagnostic_set_info_translated`
  - `diagnostics::default_text_starter`, `default_start_span_fn`, `default_text_finalizer`
  - `get_terminal_width`
  - `build_message_string`
  - `warning_enabled_at`, `option_unspecified_p`, `emitting_diagnostic_p`
  - `diagnostics::num_digits`

## Control flow
- The header presents diagnostics in two layers:
  - caller-friendly wrappers from `diagnostic-core.h` that implicitly use `global_dc`,
  - context-aware inline functions that forward directly to methods on `diagnostics::context`.
- `diagnostic_report_diagnostic` enforces a begin/end group around one explicit `diagnostic_info`, mirroring the RAII grouping style used elsewhere.
- Source rendering helpers call `maybe_show_locus` and `maybe_show_locus_as_html`, so locus output is policy-driven by the context and sink configuration rather than always emitted.

## Dependencies
- Includes `rich-location.h`, `pretty-print.h`, `diagnostic-core.h`, `diagnostics/diagnostic-info.h`, and `diagnostics/context.h`.
- Refers to HTML/XML-related output types, source-printing options, expanded locations, and frontend-controlled charset/BOM callbacks.
- Uses `in_system_header_at` and other GCC-wide facilities indirectly in macros and inline wrappers.

## Integration points
- This header is the main bridge between ordinary GCC code and the diagnostics subsystem internals.
- It exposes enough of `diagnostics::context` that front ends or middle-end components can either use simple global wrappers or manipulate context behavior directly.
- HTML and text locus helpers connect the generic diagnostics model to multiple sink/rendering backends.

## Risks
- The interface mixes macros, inline functions, globals, and external declarations, so misuse can bypass intended abstractions.
- Counter macros and `global_dc` make the API convenient but inherently global-state dependent.
- Some helpers assume non-null contexts, rich locations, and printers and assert accordingly; callers must respect those contracts.
- Because source rendering is policy-driven, callers that assume a locus will always be shown may be surprised.

## Test/build signals
- Many helpers are inline pass-throughs, so build correctness depends on the `diagnostics::context` contract remaining stable.
- Assertions in source-rendering helpers provide checking-build validation of null assumptions.
- No local tests are present; behavior is validated through end-to-end diagnostic emission and formatting.
