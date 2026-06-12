# Research: sources/gcc/gcc/analyzer/bar-chart.h

## Purpose
This header declares a small reusable helper for printing textual bar charts into GCC pretty-printers, primarily for analyzer debugging and dump output.

## Important APIs/Data Structures
- `class bar_chart`
  - `typedef unsigned long value_t`
  - `add_item(const char *name, value_t value)`
  - `print(pretty_printer *pp) const`
- Nested `item` structure storing copied item names and values.
- `auto_delete_vec<item> m_items` owns the chart rows.

## Control Flow
- The header contains no runtime control flow beyond inline constructors/destructors on `item`.
- Usage pattern is append rows, then render them once to a pretty-printer.

## Dependencies
- Relies on GCC allocation helpers such as `xstrdup` and container types.
- Needs `pretty_printer` declarations from the including context.

## Integration Points
- Implemented in `bar-chart.cc`.
- Suitable for analyzer logs, debug dumps, or any text summary that benefits from low-overhead histogram output.

## Risks
- Ownership is manual inside `item`, so the class relies on the vector/destructor path to free copied strings.
- The TODO comment suggests the utility may logically belong outside the analyzer, so long-term ownership boundaries are not fully settled.

## Test/Build Signals
- Simple enough that output inspection is likely the primary validation path.
- Compiles only in analyzer-enabled builds through the corresponding `.cc` file.
