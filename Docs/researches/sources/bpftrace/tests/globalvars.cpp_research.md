# Research: sources/bpftrace/tests/globalvars.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/globalvars.cpp`
- Purpose: tests parsing and validation of named command-line parameters managed by `GlobalVars`.
- Important symbols: `add_named_param()`, `get_named_param_vals()`, `test_named_param_error()`, and error handling via `handleErrors()` with `NamedParamError` and `UnknownParamError`.
- Dependencies: `globalvars.h`, `types.h`, `gtest/gmock`; values are exercised as `std::variant` payloads for `std::string`, `bool`, and `int64_t`.
- Integration role: verifies the CLI-to-runtime bridge for named options such as defaults, boolean toggles, integer parsing, negative values, and time-unit suffixes like `1m`.
- Risks/study notes: tests show that bare boolean flags flip to `true`; error handling is variant-driven rather than exception-based; parsing contracts like “invalid integer” and “out of range” are user-facing.
