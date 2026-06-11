# Research: sources/bpftrace/tests/tracepoint_format_parser.cpp

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/tracepoint_format_parser.cpp`
Purpose: unit-tests tracepoint format-file parsing into internal `Struct` metadata. Important symbols: `MockTracepointFormatParser` exposes protected `get_tracepoint_struct()`, and tests cover full tracepoint records, arrays, `__data_loc`, integer-type normalization, pointer parsing, and `btf_type_tag("user")` user-space address-space tagging. Dependencies/integration: depends on `tracepoint_format_parser.h`, mock `BPFtrace`, and BTF-aware test fixture `test_btf`. Risks/study notes: this file defines the accepted mini-grammar for kernel tracepoint `format` files; size/sign/type overrides and pointer/address-space handling are explicitly part of the contract.
