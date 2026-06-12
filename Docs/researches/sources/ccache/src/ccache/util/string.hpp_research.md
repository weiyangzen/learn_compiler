# Research: sources/ccache/src/ccache/util/string.hpp
## Purpose
This header declares ccache’s general-purpose string formatting, parsing, splitting, path-list conversion, and case-conversion helpers. It is the broadest text utility surface in this subset.

## Important APIs/Data Structures
Key enums are `SizeUnitPrefixType` and `TimeZone`. Major APIs include command-line formatting helpers, base16/base32 formatting and parsing, human-readable size/duration formatting, numeric parsers, percent decoding, replacement utilities, split helpers, path-list helpers, whitespace stripping, and case conversion.

## Control Flow
The header is mostly declarative with a few inline predicates and generic join helpers. Runtime logic resides in `string.cpp`, but the interface makes clear that most parsers return `tl::expected` with descriptive error strings rather than throwing.

## Dependencies
It depends on `conversion.hpp`, `time.hpp`, `tokenizer.hpp`, `tl::expected`, and standard string/chrono/span/filesystem types.

## Integration Points
Many other modules use this file for path list manipulation, digest formatting, time formatting, log message construction, option parsing, and case folding.

## Risks
Because this API surface is wide, semantic consistency matters: human-readable size defaults, duration suffix parsing, and path splitting rules can all propagate into user-visible behavior. The Windows-specific command-line formatter is especially subtle.

## Test/Build Signals
This module should have broad unit coverage due to its many pure functions. Build signals are mostly standard-library and `tl::expected` related, while behavior signals come from parser error paths and cross-platform formatting rules.
