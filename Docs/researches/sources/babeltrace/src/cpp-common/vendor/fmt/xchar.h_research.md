# Research: sources/babeltrace/src/cpp-common/vendor/fmt/xchar.h

Source group: `group-000018-7bcc031a0290`
Grouped report: `Docs/researches/groups/group-000018-7bcc031a0290_research.md`

## `sources/babeltrace/src/cpp-common/vendor/fmt/xchar.h`

- Purpose: adds wide-character and non-`char` formatting support on top of vendored fmt, covering `wchar_t` plus “exotic” character types and their format/print/join APIs.
- Important configuration:
  - Includes locale support only when `FMT_USE_LOCALE` is enabled.
  - Uses `FMT_USE_NONTYPE_TEMPLATE_ARGS` to decide whether to expose the wide `_a` literal for named arguments.
  - Treats every non-`char` character type as “exotic” via `detail::is_exotic_char`.
- Important symbols:
  - Type aliases: `wstring_view`, `wformat_parse_context`, `wformat_context`, `wformat_args`, `wmemory_buffer`.
  - `detail::format_string_char` / `format_string_char_t`: deduce the character type from a format string or compile-time format wrapper.
  - `detail::write_loc`: wide locale-aware numeric formatting bridge.
  - `detail::vformat_to(buffer<Char>&, ...)`: core non-`char` formatting entry point.
  - `basic_fstring<Char, T...>` / `basic_format_string` / `wformat_string`: compile-time checked format-string wrapper for wide/exotic char formatting.
  - Runtime/user APIs: `runtime`, `make_wformat_args`, `join(...)`, `vformat`, `format`, `format_to`, `vformat_to_n`, `format_to_n`, `formatted_size`, `vprint`, `print`, `println`, `to_wstring`.
  - Color/text-style overloads exist for wide strings via `format(text_style, ...)`.
- Dependencies:
  - Internal fmt headers: `color.h`, `format.h`, `ostream.h`, `ranges.h`.
  - Standard library: `<cwchar>`, optionally `<locale>`, plus C stdio and wide streams through APIs used here.
  - Relies on fmt internals such as `parse_format_string`, `format_handler`, `buffered_context`, iterator buffers, counting buffers, locale refs, and range join views.
- Integration role:
  - Exposes the same fmt ergonomics for wide/exotic text paths that `format.h` provides for narrow strings, so upstream code can format logs/messages/containers into `std::wstring`, wide streams, or nonstandard character buffers.
  - `join` overloads bridge ranges, initializer lists, and tuples into wide-character formatted output.
- Risks:
  - Locale-sensitive formatting is conditional and can change output depending on `FMT_USE_LOCALE` and runtime locale facets.
  - `vprint(std::FILE*, ...)` uses `std::fputws`; failure throws `system_error`, and console/file encoding behavior remains platform-dependent.
  - There are multiple overload sets for `char`, `wchar_t`, and exotic chars; template deduction mistakes can silently select different APIs or disable overloads.
  - `println` wide overloads allocate via `fmt::format` before printing, so large outputs incur an extra buffer.
- Study notes:
  - The file is mostly API surface and overload plumbing; the real formatting engine stays in fmt core, with this header supplying character-type deduction and wrappers.
  - For understanding behavior, start from `basic_fstring` compile-time checking, then follow `format` -> `vformat` -> `detail::vformat_to`.
