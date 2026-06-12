# Research: sources/gcc/gcc/diagnostics/source-printing.cc

## Purpose
This file implements GCC's diagnostic locus renderer: it turns a `rich_location` plus source-printing policy into human-readable source excerpts, either as terminal text or HTML. Its scope is broader than a simple caret printer. It handles multi-range highlighting, labels, fix-it hints, UTF-8 and tab-aware column tracking, clipping long lines to fit display width, colorization, and path/event edge decorations used by analyzer-style diagnostics.

## Important APIs/data structures
- `diagnostics::source_print_policy`: public policy wrapper that captures `source_printing_options`, location-print callbacks, file cache access, theme selection, and escape format. Its `print` and `print_as_html` methods are the main entry points used by diagnostics code.
- `diagnostics::context::maybe_show_locus` and `maybe_show_locus_as_html`: guard source rendering behind option checks, location validity checks, and deduplication against `m_last_location`.
- `layout`: internal precomputed model of what to render. It owns filtered `layout_range` entries, accepted fix-it hints, merged `line_span`s, line-number width, horizontal clip offset, and column policy.
- `layout_printer<TextOrHtml>`: templated renderer that walks a `layout` and emits either text (`to_text`) or HTML (`to_html`).
- `colorizer`: text-only stateful SGR manager that caches colors for primary/secondary ranges, fix-it insert/delete output, CFG edge rendering, and named highlight colors from `location_range`.
- `layout_range`, `layout_point`, `exploc_with_display_col`: normalized range/location wrappers that keep both byte columns and display columns, which is required because UTF-8 width and tab expansion differ from raw byte counts.
- `line_span`: represents contiguous source line regions selected for output; layout merges nearby spans differently depending on whether line numbers are enabled.
- `line_label`: temporary structure for placing label text and vertical connectors beneath a source line.
- `line_corrections` and `correction`: preprocess trailing fix-it hints into printable replacements/insertions, including consolidation of overlapping printed output.
- `char_display_policy`: extends `cpp_char_column_policy` with callbacks for how decoded characters are emitted in text and HTML forms.

## Control flow
1. `context::maybe_show_locus*` is called from higher-level diagnostic emission. It exits early when source printing is disabled, location is builtin/unknown, or the exact same simple locus was just shown.
2. `source_print_policy::print` or `print_as_html` constructs a `layout`, then a `layout_printer`, then renders.
3. `layout` constructor filters `rich_location` ranges through `maybe_add_location_range`, keeping only ranges in the same file as the primary location and rejecting incompatible or unsafely printable combinations. It separately validates fix-it hints, sorts them, computes line spans, line-number width, and horizontal clipping offset.
4. `layout_printer::print` emits an outer HTML/table structure abstraction shared by text and HTML, optionally a ruler, then iterates through merged `line_span`s. It prints gap markers or span headings when spans are disjoint.
5. For each source line, `print_line` performs: pending path-edge linkage rendering, leading newline-insertion fix-its, source line output, underline/caret annotation output, labels, and trailing fix-its.
6. `print_source_line` is byte-accurate but display-column-aware. It trims trailing whitespace, expands tabs, decodes multibyte codepoints, optionally colorizes source characters that belong to highlighted ranges, and tracks printable non-whitespace bounds.
7. `print_annotation_line` and `get_state_at_point` map ranges back onto display columns, drawing carets/underlines while suppressing misleading underline in leading/trailing whitespace of multiline ranges.
8. `print_any_labels` gathers visible labels anchored at carets on the current row, sorts them, assigns non-overlapping label rows from right to left, and prints vertical bars and optional CFG link connectors.
9. `print_trailing_fixits` builds `line_corrections`, consolidates overlapping printed fix-it regions into wider synthetic replacements where possible, then emits delete underlines and replacement/inserted text.

## Dependencies
- GCC diagnostics core: `diagnostic.h`, `gcc-rich-location.h`, `text-range-label.h`, `diagnostics/source-printing-effects.h`.
- Source/line mapping and file access: `cpplib.h`, line-map expansion helpers, `diagnostics/file-cache.h`.
- Formatting/output backends: `pretty_printer`, `xml::printer`, `xml`, `diagnostics/color.h`.
- Text-graphics support for event links: `text-art/types.h`, `text-art/theme.h`.
- Selftest infrastructure: `selftest.h`, `diagnostics/selftest-context.h`, `diagnostics/selftest-source-printing.h`.

## Integration points
- Consumes `rich_location`, `location_range`, `fixit_hint`, and `range_label` produced elsewhere in GCC front ends and analyzer passes.
- Uses `diagnostics::context` callbacks for span headings, so output can integrate with existing location formatting policy.
- Updates `source_effect_info` with leading/trailing edge columns, allowing multi-event diagnostic paths to stitch link decorations across separately rendered loci.
- HTML mode integrates with `html_label_writer` and named highlight colors, so downstream HTML sinks can style labels and ranges consistently.
- `gcc_rich_location::add_location_if_nearby` reuses `layout` filtering logic to decide whether a candidate secondary location fits into already chosen spans.

## Risks
- The code explicitly rejects many awkward location combinations rather than approximating them; diagnostics built from macro expansion or cross-file ranges may silently lose secondary highlights.
- Correctness depends on keeping byte-column and display-column logic separate. Regressions around tabs, invalid UTF-8, or escape rendering can shift carets and fix-it overlays.
- Label and CFG edge rendering assumes a simplified shape of incoming/outgoing links. The comments note that callers may need to split labels across `rich_location` instances or output will be wrong.
- Fix-it rendering only robustly supports one-line effects, plus a special case for newline insertion at start-of-line. Multiline replacements/deletions are intentionally treated as impossible fix-its.
- The file is large and highly stateful; changes in one rendering path can easily perturb selftest baselines across text, HTML, UTF-8, and fix-it scenarios.

## Test/build signals
- The file contains an extensive `#if CHECKING_P` selftest suite ending in `source_printing_cc_tests()`.
- Selftests exercise:
  - line-span sorting/merging
  - single-line and multiline caret/range output
  - UTF-8 width accounting and clipping offsets
  - tab expansion
  - label placement
  - nearby-location admission
  - newline and non-newline fix-it behavior
  - consolidation of overlapping fix-its
  - escaping invalid bytes and Unicode output modes
  - line-number width transitions across multi-line ranges
- Build-time signals include heavy use of `gcc_assert`/`gcc_unreachable`, so checked builds are expected to catch invariant violations in layout normalization and rendering.
