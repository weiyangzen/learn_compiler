# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_int_with_void.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_int_with_void.c`
Purpose: negative signature-mismatch fixture: replacing an `int`-return target with a `void` function. The only symbol is `test_freplace_int_with_void()` on `SEC("freplace/global_func2")`; integration is loader type checking.
