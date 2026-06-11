# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/string_kfuncs_failure2.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/string_kfuncs_failure2.c`
Negative length-bound test for string kfuncs using `long_str[XATTR_SIZE_MAX + 1]`. Each syscall program calls a different string kfunc on the oversized buffer; it depends on `XATTR_SIZE_MAX` as the boundary oracle, and the key study note is that overlong-string rejection is exercised at runtime across comparison/search APIs.
