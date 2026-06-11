# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/stream_fail.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stream_fail.c`
Purpose: negative argument-validation tests for `bpf_stream_vprintk`. It checks null vararg pointer rejection, scalar pointer rejection, and non-const format-string rejection through expected verifier messages. Integration role is API contract coverage for stream printing.
