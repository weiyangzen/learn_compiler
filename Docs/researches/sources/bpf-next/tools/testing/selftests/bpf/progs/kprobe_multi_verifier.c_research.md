# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_verifier.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_verifier.c`
Purpose: verifier range tests for `kprobe.session` return values. Returning `0` or `1` is accepted; returning `2` is rejected with the expected scalar-range diagnostic. Integration role: documents the binary contract for session kprobe programs.
