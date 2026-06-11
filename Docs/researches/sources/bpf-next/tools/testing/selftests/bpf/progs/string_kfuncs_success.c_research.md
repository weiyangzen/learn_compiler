# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/string_kfuncs_success.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/string_kfuncs_success.c`
Positive functional coverage for the string kfunc suite, centered on `str[] = "hello world"` and the `__test(retval)` macro expanding to `SEC("syscall") __success __retval(...)`. It validates return conventions for equality, ordering, offsets, `-ENOENT`, and empty-needle cases; this file is the baseline counterpart to the failure tests and is useful for learning exact helper semantics.
