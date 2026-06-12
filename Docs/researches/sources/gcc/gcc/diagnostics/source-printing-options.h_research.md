# Research: sources/gcc/gcc/diagnostics/source-printing-options.h

## Purpose
`source-printing-options.h` collects the user-visible and plugin-visible knobs that control how GCC quotes source code inside diagnostics. It centralizes caret, range, label, line-number, ruler, and event-link display policy.

## Important APIs/Data Structures
- `diagnostics::source_printing_options`: option bundle used by contexts and source-print policies.
- Fields:
  - `enabled`
  - `max_width`
  - `caret_chars[rich_location::STATICALLY_ALLOCATED_RANGES]`
  - `colorize_source_p`
  - `show_labels_p`
  - `show_line_numbers_p`
  - `min_margin_width`
  - `show_ruler_p`
  - `show_event_links_p`

## Control Flow
- The struct is passive configuration; rendering code reads these booleans and widths to decide whether and how to print annotated source.
- `caret_chars` allows per-range marker customization, which selftest code in this subset uses directly.
- `show_event_links_p` is the option-level bridge to path-style inline control-flow visualization.

## Dependencies
- Includes `rich-location.h` for the static caret-array bound.
- Otherwise acts as a leaf configuration header.

## Integration Points
- Used by diagnostic contexts and selftest helpers such as `test_context` to configure source output.
- Supports inline path rendering through `show_event_links_p`.
- Interacts conceptually with `source-printing-effects.h`, which describes extra visual linkage state.

## Risks
- The struct exposes many independent toggles, so some combinations may be under-tested.
- `caret_chars` relies on the static range bound from `rich_location`; mismatches in caller expectations can trigger assertions elsewhere.
- As a shared configuration object, silent default changes can have wide output impact across diagnostics, selftests, and machine-readable snippets.

## Test/Build Signals
- The selftest context in this subset sets and mutates these options directly, so source-printing selftests are the main validation path.
- The comments map several fields to command-line flags, providing a clear trace from user options to renderer behavior.
