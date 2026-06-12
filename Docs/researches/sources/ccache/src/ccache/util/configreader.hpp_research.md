# Research: sources/ccache/src/ccache/util/configreader.hpp

## Purpose
Declares a small iterator-like parser for configuration text with indentation-based continuation semantics.

## Important APIs/data structures
Defines `ConfigReader`, nested `Error`, `RawItem`, and `Item`, plus methods `read_next_raw_item()` and `read_next_item()`.

## Control flow
The API allows consumers to step through configuration entries in either raw-span form or normalized string form. Internally the object stores the original buffer, split lines, discovered items, optional constructor-time error, and current cursor index.

## Dependencies
Depends on `tl::expected`, strings, vectors, maps-like standard types, and optionals.

## Integration points
It is a reusable parsing primitive for config files where indentation continues values and comments should be skipped.

## Risks
The reader owns only views into the original config string, so the original buffer must outlive the reader. Consumers also need to choose between raw and normalized forms carefully based on whether formatting matters.

## Test/build signals
The explicit `Error` shape with line numbers indicates intended direct use in diagnostics and parser tests.
