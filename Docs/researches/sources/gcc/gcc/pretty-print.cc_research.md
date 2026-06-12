# Research: sources/gcc/gcc/pretty-print.cc

## Purpose
This is GCC's core language-independent pretty-print implementation. It handles formatted diagnostic text, tokenization, wrapping, prefixes, quoting, color and URL markup, UTF-8 handling, stream emission, and a large selftest suite for the formatting pipeline.

## Important APIs/Data Structures
- `text_info`: carries a format string, varargs pointer, `errno` value for `%m`, optional data payloads, and optional `rich_location`.
- `output_buffer`: owns the formatted-text obstack, chunk obstack, current formatted-chunk stack, output stream, line length, and digit buffer.
- `pretty_printer`: central stateful printer with wrapping, prefix, token-printer hook, format postprocessor hook, color/highlight flags, URL mode, and stream output methods.
- Token infrastructure:
  - `pp_token` and token subclasses (`text`, begin/end color, begin/end quote, begin/end URL, `event_id`, `custom_data`).
  - `pp_token_list`: intrusive token list with operations for append, splice, remove, replace custom tokens, merge text tokens, and apply URLification.
  - `pp_formatted_chunks`: stack-managed storage for phase-1/phase-2 chunk arrays.
- Public entry points include `pp_printf`, `pp_printf_n`, `pp_verbatim`, `pp_output_formatted_text`, `pp_flush`, `pp_really_flush`, `pp_string`, `pp_character`, `pp_unicode_character`, `identifier_to_locale`, `pretty_printer::begin_url`, and `pretty_printer::end_url`.

## Control Flow
The central formatting path is explicitly split into three phases.

Phase 1 is `format_phase_1`. It scans `text_info::m_format_spec`, copies literal text into chunk token lists, and recognizes a small set of format escapes immediately (`%%`, `%m`, quote markers, URL and color terminators). Other format specifiers are recorded as formatter chunks with argument numbering metadata.

Phase 2 is `format_phase_2`. It walks the formatter chunks, decodes modifiers such as `q`, `w`, `z`, `t`, `+`, `#`, and precision handling, consumes `va_args`, and emits structured token lists for each argument expansion. If a client-specific `printer_fn` or `format_postprocessor` is installed, phase 2 is where those hooks participate.

Phase 3 is `pp_output_formatted_text`. It consolidates all chunk token lists into one `pp_token_list`, resolves `custom_data`, merges consecutive text tokens, optionally applies a `urlifier`, and finally emits via either the installed `token_printer` or `default_token_printer`.

Actual text output is then handled by helper routines such as `pp_append_text`, `pp_maybe_wrap_text`, `pp_write_text_to_stream`, and the URL/color/quote emitters. Wrapping and prefix emission are stateful: `pretty_printer::emit_prefix`, `pp_newline`, `pp_character`, and `pp_indent` update `m_line_length`, `m_indent_skip`, and prefix state.

Outside the formatting pipeline, the file also contains platform and encoding support. The MinGW block translates ANSI escapes and UTF-8 for Windows consoles. `decode_utf8_char` validates and decodes UTF-8 sequences. `identifier_to_locale` converts identifiers into locale-safe display text, using iconv when possible and fallback escaping otherwise. URL emission uses OSC 8 escape sequences in ST or BEL form depending on `diagnostic_url_format`.

## Dependencies
- Includes `pretty-print.h`, `pretty-print-format-impl.h`, `pretty-print-markup.h`, and `pretty-print-urlifier.h` for its own interface layers.
- Depends on diagnostic support libraries for colors, event ids, dumping, and highlight color names.
- Uses GCC allocation/storage helpers (`obstack`, `auto_obstack`, `xmalloc`, `xstrdup`).
- Uses `intl.h` for translations, `ngettext`, and locale-sensitive quote strings.
- Uses `iconv` when available and Win32 console APIs under `__MINGW32__`.
- Uses `selftest.h` for extensive in-file regression coverage.

## Integration Points
- This is the foundation used by front ends and diagnostic subsystems across GCC.
- `printer_fn` lets language front ends implement custom `%` escapes while still using the common buffering and markup machinery.
- `format_postprocessor` supports delayed front-end-specific fixups after argument formatting.
- `token_printer` lets alternate output formats consume structured tokens instead of flat strings.
- `urlifier` plugs in between token consolidation and final emission.
- `pp_markup::context` and `pp_element` support structured higher-level diagnostic elements such as quoted string lists and event ids.

## Risks
- The code is highly stateful across obstacks, current chunk stacks, and wrapping mode; misuse of push/pop ordering or token lifetimes can invalidate storage.
- `custom_data` handling assumes replacement before final printing; failures fall into `gcc_unreachable()`.
- UTF-8 and locale conversion paths are platform-sensitive and have multiple fallback behaviors, so visible output may differ by host configuration.
- URL and color output are terminal/protocol dependent; the printer can emit escapes the consumer ignores or mishandles.
- Phase 1 and phase 2 support a complex GCC-specific format language, so new specifier changes are easy to regress if chunking, numbering, and `va_arg` consumption are not kept aligned.

## Test/Build Signals
- The file contains a broad selftest suite under `CHECKING_P`, including:
  - basic formatting and token behavior (`test_basic_printing`, `test_pp_format`, merge/custom token tests),
  - stack and nested formatting behavior,
  - prefixes and wrapping,
  - URL emission and URLification,
  - UTF-8 handling,
  - comma-separated quoted string markup.
- `pretty_print_cc_tests()` aggregates these checks, making this file one of the stronger local correctness signal sources in the subset.
