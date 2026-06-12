# Research: sources/gcc/gcc/diagnostics/selftest-context.h

## Purpose
`selftest-context.h` declares a convenience diagnostics context specialized for selftests. It provides a controlled environment for emitting diagnostics and toggling source-printing options without using production stderr-oriented formatting.

## Important APIs/Data Structures
- `diagnostics::selftest::test_context`: subclass of `context`.
- Static `start_span_cb`: normalized filename span callback used to stabilize textual output.
- `report(...)`: variadic wrapper for reporting diagnostics into the test context.
- `test_show_locus(rich_location &)`: helper for extracting rendered source/annotation text.
- Inline setters: `colorize_source`, `show_labels`, `show_line_numbers`, `show_ruler`, `show_event_links`, and `set_caret_char`.

## Control Flow
- The entire declaration is under `#if CHECKING_P`, so it only exists in checking builds.
- Callers construct `test_context`, flip inline options as needed, then call `report` or `test_show_locus` to exercise diagnostics formatting.
- `set_caret_char` explicitly guards range indices against `rich_location::STATICALLY_ALLOCATED_RANGES`.

## Dependencies
- Depends on the surrounding diagnostics context and source-printing option structures exposed by GCC diagnostic headers.
- Uses `ATTRIBUTE_GCC_DIAG` to keep test helper formatting checked at compile time.

## Integration Points
- Serves as the entry point for selftests that need to inspect source output, path rendering, and diagnostic grouping.
- Pairs with `selftest-context.cc` for implementation and with `selftest-source-printing.h` fixtures for file-backed source tests.

## Risks
- As a convenience wrapper, it exposes many knobs that can produce unrealistic combinations compared with production contexts.
- The header assumes clients understand the lifecycle of the underlying diagnostics context and printer buffers.
- The compile-time guards mean code that accidentally depends on `test_context` cannot build in production mode.

## Test/Build Signals
- This file is exclusively test infrastructure.
- `ATTRIBUTE_GCC_DIAG` on `report` and `gcc_assert` in inline helpers improve checked-build feedback for malformed test code.
