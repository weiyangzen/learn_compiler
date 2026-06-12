# Research: sources/ccache/src/ccache/util/string.cpp
## Purpose
`string.cpp` implements the text-processing utility layer: formatting hashes and durations, parsing human-facing numeric strings, escaping command lines, splitting strings and path lists, and doing case and replacement operations.

## Important APIs/Data Structures
Notable functions are `format_argv_as_win32_command_string`, `format_base16`, `format_base32hex`, `format_legacy_digest`, `format_human_readable_size`, `parse_base16`, `parse_duration`, `parse_size`, `parse_signed`, `parse_unsigned`, `percent_decode`, and the split helpers built on `Tokenizer`.

## Control Flow
Formatting functions are straightforward transformations. Parsing functions validate structure, then either return parsed values or descriptive `tl::unexpected` strings. `parse_duration` separates the numeric prefix from one- or two-character unit suffixes. `parse_size` uses `strtod`, optional whitespace skipping, and suffix-based multiplier expansion. `percent_decode` scans linearly and validates hex pairs before decoding.

## Dependencies
It depends on `assertions.hpp`, `bytes.hpp`, `expected.hpp`, `filesystem.hpp`, `format.hpp`, `time.hpp`, and standard algorithms/cctype. Path-list operations use a platform-specific delimiter constant.

## Integration Points
Higher-level config and command-line code can use this module for user input parsing. Hash/digest utilities and logging also depend on its formatting functions, while path helpers rely on its case-folding behavior on Windows.

## Risks
Several parsers intentionally apply ccache-specific defaults, such as treating a bare size as GiB-based. Command-line escaping on Windows is delicate, and path splitting has platform-sensitive edge cases.

## Test/Build Signals
This file is a strong unit-test candidate because most functions are pure. Cross-platform signals include `;` vs `:` path-list delimiters and Windows command-line quoting behavior.
