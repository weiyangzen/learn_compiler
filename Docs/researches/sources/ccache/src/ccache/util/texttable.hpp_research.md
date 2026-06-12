# Research: sources/ccache/src/ccache/util/texttable.hpp
## Purpose
This header declares a lightweight utility for rendering aligned plain-text tables with optional headings and column spans.

## Important APIs/Data Structures
The main types are `TextTable` and nested `TextTable::Cell`. Cells carry text, alignment, heading status, and `m_colspan`. Public APIs are `add_heading`, `add_row`, and `render`, plus cell modifiers `colspan`, `left_align`, and `right_align`.

## Control Flow
The header is declarative. It signals that the render path will compute column widths across rows and respect colspan metadata.

## Dependencies
It depends only on standard size, integer, string, string_view, and vector headers.

## Integration Points
Any ccache status/reporting code that wants aligned terminal output can use this abstraction instead of hand-building padded strings.

## Risks
The API assumes a simple space-separated text table model. Complex Unicode width handling or nested layouts are out of scope.

## Test/Build Signals
The implementation in `texttable.cpp` should be validated with mixed alignment and colspan cases.
