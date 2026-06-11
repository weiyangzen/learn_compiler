# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_override.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_override.c`
Purpose: tests `bpf_override_return()` from both multi-kprobe and classic kprobe contexts. Each program gates on `pid` and then overrides the probed function’s return to `123`. Risk focus is attach-type support for override semantics.
