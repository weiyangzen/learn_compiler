# Research: sources/bpftrace/tests/pre_type_check.cpp

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/pre_type_check.cpp`
Purpose: unit-tests the `CreatePreTypeCheckPass()` diagnostics layer before full type resolution. Important symbols: `test()` builds a targeted pass pipeline from parse through map sugar into pre-type-check, captures `ast.diagnostics()`, and checks substring/error-context output; `clean_prefix()` normalizes multiline fixtures. Dependencies/integration: relies on mock `BPFtrace`, mock function metadata, parser, attachpoint/probe expansion, builtin/map-sugar passes, and GoogleTest/GoogleMock matchers. Risks/study notes: this file encodes semantic contract for variable scoping, shadowing, undefined/use-before-assignment warnings, builtin argument-count validation, safe-mode warnings, probe-specific builtin availability, and meta-context restrictions; message text and source-span formatting are part of the tested ABI for diagnostics.
