# Research: sources/bpftrace/src/ast/integer_types.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/integer_types.cpp`
Purpose: infer the narrowest integer `SizedType` for literal values. Important behavior: `get_integer_type(uint64_t)` chooses signed widths up to `INT64_MAX`, otherwise `UInt64`, and marks nonnegative signed-fit literals as sign-flexible; overloads for signed-only optional and `int64_t` cases pick minimal signed widths. Dependencies/integration: likely used in parsing/type-checking of integer literals. Risks/study notes: sign-flexibility is semantically important for later type resolution; this file encodes that policy centrally.
