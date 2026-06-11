# Research: sources/babeltrace/src/cpp-common/vendor/fmt/color.h

Source group: `group-000016-20b51d6dbfa6`
Grouped report: `Docs/researches/groups/group-000016-20b51d6dbfa6_research.md`

## `sources/babeltrace/src/cpp-common/vendor/fmt/color.h`
- Purpose: ANSI styling extension for bundled `fmt`; adds typed colors, emphasis flags, style composition, and styled formatting/printing helpers on top of `format.h`.
- Important symbols/configuration:
  - `enum class color`: large RGB named-color table encoded as `uint32_t`.
  - `enum class terminal_color`: 8/16-color terminal palette using ANSI numeric codes.
  - `enum class emphasis`: bitmask-style text attributes (`bold`, `underline`, `reverse`, etc.).
  - `struct rgb`: converts from channels, raw hex, or `color`.
  - `detail::color_type`: 26-bit packed discriminator/value for RGB vs terminal color.
  - `class text_style`: 64-bit packed foreground/background/emphasis state; `operator|=` rejects incompatible terminal-color merges via overflow-bit trick.
  - `fg(...)`, `bg(...)`, `styled(...)`, `print(...)`, `format(...)`, `format_to(...)`: public styling entry points.
  - `detail::ansi_color_escape`: builds actual escape sequences for RGB, terminal colors, and emphasis.
- Dependencies: directly depends on `format.h` types/macros such as `buffer`, `memory_buffer`, `basic_format_args`, `formatter`, `string_view`, `report_error`, `FMT_STRING`, and iterator helpers in `detail`.
- Integration role: header-only adapter that lets higher-level fmt APIs emit ANSI-decorated text without changing core formatting semantics; used both for whole-message styling and per-argument styling via `styled_arg`.
- Risks:
  - Emits raw ANSI escapes unconditionally; no terminal capability detection here.
  - `text_style` merge semantics are subtle; combining terminal colors with other colors throws.
  - `ansi_color_escape` detects background mode by comparing `esc` against a specific literal, which is compact but brittle if call sites change.
  - Reset is appended whenever non-default style is used, so truncated writes could leave terminal state inconsistent.
- Study notes: understand `text_style` bit layout first, then `detail::vformat_to`, then `formatter<styled_arg<...>>`; those three pieces explain almost all control flow.
