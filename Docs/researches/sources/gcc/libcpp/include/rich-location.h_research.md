# Research: sources/gcc/libcpp/include/rich-location.h

## Purpose
`rich-location.h` defines libcpp's structured diagnostic-location model. It extends plain `location_t` values into multi-range highlights, labels, fix-it hints, path annotations, and output-mode flags so diagnostics can describe source problems precisely and machine-readably.

## Important APIs/Data Structures
- `range_display_kind` controls whether a range shows a caret, underline only, or only the surrounding source lines.
- `location_range` stores one location/range plus optional `range_label` and highlight color.
- `semi_embedded_vec<T, N>` is a small-vector helper used to avoid heap allocation for the common case of few ranges or fix-its.
- `rich_location` is the main class. It owns:
  - `m_ranges`, with three statically embedded slots by default.
  - `m_fixit_hints`, with two embedded slots by default.
  - flags for cached expansion, impossible fix-its, auto-apply suppression, and output escaping.
  - an optional diagnostic path pointer.
- `range_label` is an abstract interface for lazily generating localized label text and optional label effects.
- `fixit_hint` models insertions, replacements, and deletions uniformly as half-open replacement ranges `[start, next_loc)`.

## Control Flow
- Construction starts from an initial `location_t`, optionally with a label and highlight color.
- Callers then add or replace ranges with `add_range` / `set_range`, inspect them with `get_range`, and optionally override the displayed column.
- Fix-it construction is incremental through `add_fixit_insert_before`, `add_fixit_insert_after`, `add_fixit_remove`, and `add_fixit_replace`.
- `rich_location` internally rejects unsupported fix-it shapes such as macro-expansion edits, impossible line-map transitions, or unsupported multiline edits. When any fix-it becomes impossible, the class disables fix-it output atomically through `m_seen_impossible_fixit`.
- Diagnostic rendering later queries range labels lazily through `range_label::get_text`, which avoids expensive label generation for suppressed warnings.

## Dependencies
- Includes `label-text.h` and relies on `line_maps`, `location_t`, `source_range`, and `expanded_location` from `line-map.h` via surrounding includes.
- Uses GCC allocation helpers like `XNEWVEC`, `XRESIZEVEC`, and `XDELETEVEC` inside `semi_embedded_vec`.
- Refers to `diagnostics::label_effects` and `diagnostics::paths::path` as integration hooks into a broader diagnostics subsystem.

## Integration Points
- `cpplib.h` uses `rich_location *` in diagnostic callback signatures and error/warning helper APIs, making this class central to structured diagnostics.
- `line-map.h` provides the location and range semantics that `rich_location` stores and expands.
- Front ends provide concrete `range_label` subclasses to annotate types, operands, and related expressions.

## Risks
- Fix-it legality is intentionally conservative. Callers that assume every suggested edit can be represented will silently lose all fix-its for a diagnostic if one hint is impossible.
- The class is short-lived and stack-oriented by design; storing long-lived pointers to labels, paths, or line tables would be unsafe.
- `semi_embedded_vec` keeps manual allocation logic in a header template, so subtle ownership or bounds bugs would be widespread if introduced.
- Accurate output depends on correct macro/location expansion from `line_maps`; bad locations produce misleading highlights even if the API usage is correct.

## Test/Build Signals
- The header contains extensive explanatory examples for carets, labels, and fix-it patterns, which act as behavioral documentation for regression testing.
- Small-vector behavior and move/copy policies are compile-time visible; misuse is likely to surface during build.
- There are no executable tests here, but diagnostic snapshot tests downstream are the natural validation surface.
