# Research: sources/gcc/gcc/text-art/ruler.h

## Purpose
Declares the `x_ruler` API for labeled range annotations.

## Important APIs/Data Structures
Key data types include x_ruler, label_dir, label_kind, label. Important member-function surfaces include size_t. Notable direct dependencies include text-art/canvas.h.

## Control Flow
The header mainly declares types, contracts, and inline helpers; detailed control flow lives in the corresponding implementation files or in downstream callers.

## Dependencies
Depends on GCC diagnostic/pretty-print infrastructure and on the shared text-art geometry/style types. Direct includes show coupling to text-art/canvas.h.

## Integration Points
Integrates with GCC diagnostic rendering via `pretty_printer`, with text-art consumers such as tables, widgets, themes, or dump helpers, and with selftests in checking builds.

## Risks
The main risk areas are greedy label-placement and overlap handling. These files sit on shared subsystem paths, so small mistakes can propagate widely into diagnostics or selftests.

## Test/Build Signals
For headers, the primary signal is successful compilation and linkage of downstream translation units.
