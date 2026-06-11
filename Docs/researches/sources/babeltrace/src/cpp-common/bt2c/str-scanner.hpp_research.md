# Research: sources/babeltrace/src/cpp-common/bt2c/str-scanner.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/str-scanner.hpp`
- Purpose: declares the general-purpose string scanner/lexer used by JSON parsing and similar text grammars.
- Important symbols: `StrScanner`, `tryScanConstInt<ValT>()`, `tryScanConstUInt()`, `tryScanConstSInt()`, `tryScanConstReal()`, `tryScanLitStr()`, `loc()`, `_tryNegateConstInt()`.
- Dependencies/integration: depends on `Logger`, `Regex`, `TextLoc`; public API always tracks source position for diagnostics.
- Risks/study notes: `tryScanConstInt()` also relies on `errno` but does not clear it before `strtoull()`. More seriously, `_tryNegateConstInt<long long>()` allows the `LLONG_MIN` magnitude case, casts to `long long`, then multiplies by `-1`, which is overflow/UB for two’s-complement `LLONG_MIN`. Backtracking via `at()` is documented as unsafe across newlines, but number parsing only backtracks over non-newline spans.
