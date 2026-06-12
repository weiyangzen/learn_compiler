# Research: sources/gcc/gcc/pretty-print-format-impl.h

## Purpose
`pretty-print-format-impl.h` defines the tokenized internal representation used by GCC’s `pp_format` / `pp_output_formatted_text` pipeline. Instead of formatting directly onto character buffers, it models formatted output as token lists so quoting, colors, URLs, event ids, custom payloads, and output-format-specific lowering can interact safely across multiple formatting phases.

## Important APIs/Data Structures
- `pp_token`: base token node with `kind`, intrusive `m_prev`/`m_next` links, custom obstack allocation, and debug dumping.
- Token subclasses:
  - `pp_token_text`
  - `pp_token_begin_color` / `pp_token_end_color`
  - `pp_token_begin_quote` / `pp_token_end_quote`
  - `pp_token_begin_url` / `pp_token_end_url`
  - `pp_token_event_id`
  - `pp_token_custom_data`
- `pp_token_custom_data::value`: polymorphic payload interface with `dump` and `as_standard_tokens`, allowing some custom tokens to lower into standard tokens while others remain for custom printers.
- `pp_token_list`: owns a doubly linked token sequence allocated from an `obstack`; provides append, merge, remove, replace-custom-token, and URLification operations.
- `pp_formatted_chunks`: stack-structured container holding alternating literal and format-specifier chunks during nested formatting.
- `is_a_helper` specializations provide typed kind checks for token subclasses.

## Control Flow
- Phase 1 of formatting stores literal text and format directives as `pp_formatted_chunks`, each chunk holding a `pp_token_list`.
- Phase 2 replaces odd-numbered format chunks with formatted token lists, allowing constructs like `%qs` to become explicit quote tokens around text rather than raw characters.
- Phase 3 merges chunk lists into one stream, lowers eligible custom tokens, merges adjacent text, optionally applies URLification to quoted text, and then emits tokens with wrapping or via an overridden token printer.
- Allocation is obstack-based throughout, so tokens are intentionally short-lived and scoped to the current formatting level.

## Dependencies
- Includes `pretty-print.h` and `diagnostics/event-id.h`.
- Uses `label_text`, `obstack`, `pretty_printer`, `output_buffer`, and `urlifier` types supplied by the surrounding pretty-print subsystem.
- Relies on GCC runtime helpers such as `gcc_assert` and `DISABLE_COPY_AND_ASSIGN`.

## Integration Points
- This header is an implementation detail of `pp_format`, but it is the key bridge between high-level formatting directives and backend-specific output representations.
- Supports multiple output styles, explicitly including plain text, SARIF-like URL/event handling, and optimization-record payload transport.
- `pp_markup::context` and markup helpers reference `pp_token_list`, so this file underpins newer structured-markup additions as well.
- The `pp_formatted_chunks` stack supports re-entrant formatting, such as diagnostic starters that trigger formatting while formatting is already in progress.

## Risks
- Lifetime rules are strict: tokens are allocated from the pretty-printer’s chunk obstack and must not escape the current formatting phase stack.
- The intrusive list structure and custom allocation improve performance but raise the cost of pointer corruption or incorrect token splicing.
- Because custom tokens may remain for output-format-specific printers, edits can break either the generic lowering path or a specialized backend path without immediate local compiler errors.
- The design intentionally separates logical tokens from emitted text; regressions often manifest as misplaced quotes/colors/URLs rather than crashes.

## Test/Build Signals
- The extensive in-header documentation of the three formatting phases is a strong maintenance signal and effectively part of the contract.
- This header is template- and inline-heavy, so compile coverage across all includers matters more than isolated compilation.
- Debug support exists through `dump()` methods on tokens and formatted chunks, providing an internal inspection signal during pretty-printer debugging.
