# Research: sources/bpftrace/tests/runtime/engine/parser.py

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/runtime/engine/parser.py`
Purpose: declarative parser for runtime test case files. Important symbols/configuration: `TestStruct` namedtuple defines the directive schema; `Expect` stores expectation mode; `TestParser.read_all()` walks `./runtime` excluding `engine/scripts/outputs`; `__read_test_struct()` parses directives like `PROG`, `RUN`, `EXPECT_*`, `REQUIRES_FEATURE`, `NEW_PIDNS`, `RETURN_CODE`, `LOCALIZE_TIMESTAMPS`, with multiline continuation based on indentation relative to the previous directive name. Dependencies/integration: consults `Runner.get_bpffeature()` to validate feature names. Risks/study notes: directive parsing is strict and raises `RequiredFieldError`, `UnknownFieldError`, or `InvalidFieldError`; adding directives requires updating both this parser and docs.
