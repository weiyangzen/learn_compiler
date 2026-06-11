# Research: sources/babeltrace/src/cpp-common/bt2c/str-scanner.cpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/str-scanner.cpp`
- Purpose: implements scanning primitives for literal strings, tokens, JSON-style real numbers, whitespace handling, and escape processing.
- Important symbols: static `_realRegex`, `skipWhitespaces()`, `_appendEscapedUnicodeChar()`, `_tryAppendEscapedChar()`, `tryScanLitStr()`, `tryScanToken()`, `tryScanConstReal()`.
- Dependencies/integration: pairs with `str-scanner.hpp`, uses `Regex`, `Logger`, and error-logging macros for precise diagnostics.
- Risks/study notes: surrogate-pair `\u` sequences are explicitly unsupported; `tryScanLitStr()` returns an empty `string_view` both for failure and for valid `""`, so callers must distinguish by `.data()`, not `.empty()`. `tryScanConstReal()` checks `errno == ERANGE` without clearing `errno` before `strtod()`, so stale `errno` could cause false failure.
