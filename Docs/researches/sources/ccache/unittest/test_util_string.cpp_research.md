# Research: sources/ccache/unittest/test_util_string.cpp

## Purpose
This file is the main utility-string specification suite. It covers command-line formatting, binary/text encoding helpers, human-readable formatting, numeric parsing, splitting/replacing helpers, percent decoding, and case/whitespace normalization.

## Important APIs/data structures
- Formatting helpers: `format_argv_as_win32_command_string`, `format_argv_for_logging`, `format_base16`, `format_base32hex`, `format_duration`, `format_human_readable_diff`, `format_human_readable_size`, `format_iso8601_timestamp`.
- Parsing helpers: `parse_base16`, `parse_double`, `parse_duration`, `parse_signed`, `parse_size`, `parse_umask`, `parse_unsigned`.
- Structural helpers: `join`, `join_path_list`, `replace_all`, `replace_first`, `split_into_strings`, `split_into_views`, `split_once`, `split_option_with_concat_path`, `split_path_list`, `strip_whitespace`, `to_lowercase`, `to_uppercase`, `percent_decode`.

## Control flow
The suite is a long sequence of focused test cases, each dedicated to one helper or one related family. The breadth of the case list shows that the file is used as a golden-spec layer for both formatting and parsing behavior, including edge-heavy helpers like size/duration parsing and path-list splitting.

## Dependencies
It depends on `ccache/util/string.hpp`, `ccache/util/bytes.hpp`, doctest, chrono literals, and ostream/vector support.

## Integration points
These helpers are reused throughout config parsing, logging, hashing, path handling, and command execution. Several other test files depend on the exact string semantics covered here, especially `Config`, `Args`, hashing, and path-related code.

## Risks
This suite is broad but not all subcases were inspected line-by-line here; however, the test-case inventory shows it is the canonical contract for many small helpers. Because these helpers are widely reused, a regression in this file can cascade across unrelated modules.

## Test/build signals
`util::string` is a high-signal broad regression suite. Passing it usually means many shared formatting/parsing helpers still match established behavior.
