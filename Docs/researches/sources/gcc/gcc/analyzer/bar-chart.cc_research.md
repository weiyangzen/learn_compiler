# Research: sources/gcc/gcc/analyzer/bar-chart.cc

## Purpose
This file implements a tiny pretty-printer bar chart utility used in analyzer dumps and debugging output.

## Important APIs/Data Structures
- `bar_chart::add_item(const char *name, value_t value)`: appends a copied item.
- `bar_chart::print(pretty_printer *pp) const`: renders the chart.
- `bar_chart::print_padding(pretty_printer *pp, size_t count)`: emits spacing.
- Internal `item` records store copied names, cached string lengths, and numeric values.

## Control Flow
- `print` first scans all items to compute:
  - maximum name width
  - maximum numeric width
  - maximum value for scaling
- It then renders each row as `name: value|#####...|`, left-padding names and right-padding values for alignment.
- Bar widths scale proportionally against the maximum value, with a capped bar-area width derived from an assumed line width of 76 characters.

## Dependencies
- GCC `pretty_printer`.
- Container utilities such as `auto_delete_vec`.
- Header declaration from `bar-chart.h`.

## Integration Points
- Intended for analyzer dumps rather than end-user diagnostics.
- Can be reused by any analyzer component that wants compact textual histograms in logs or debug printers.

## Risks
- Uses `sprintf` with `%li` while `value_t` is `unsigned long`; it works on common platforms but is loosely specified stylistically.
- The rendering width is hard-coded and terminal-oriented.
- The utility does not sort items or handle extremely long labels specially.

## Test/Build Signals
- Analyzer-only build gating via `ENABLE_ANALYZER`.
- Visual inspection of aligned rows is the main correctness signal.
