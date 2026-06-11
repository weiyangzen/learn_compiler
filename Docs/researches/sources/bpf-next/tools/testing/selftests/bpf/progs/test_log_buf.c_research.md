# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_log_buf.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_log_buf.c`
Tiny log-buffer test with one valid and one invalid program. `good_prog` returns a safe array element after touching `ctx`, while `bad_prog` performs out-of-bounds access using volatile `off`. It exists to exercise verifier log contents and offset fixups.
