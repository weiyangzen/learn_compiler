# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_snprintf.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_snprintf.c`
Comprehensive `BPF_SNPRINTF` format-string test covering integers, IPv4/IPv6, symbols, pointers, strings, padding, overflow, zero-buffer length queries, and no-argument formatting. Important globals store output strings and return values (`num_out`, `ip_out`, `sym_out`, etc.), with `schedule` used as a symbol-format target. It integrates as helper-formatting correctness coverage; study the deliberate edge cases like `%0900000X` and too-small buffers.
