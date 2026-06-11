# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ringbuf.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ringbuf.c`
Core ringbuf behavior test using `bpf_ringbuf_reserve()`, `submit`, `discard`, `output`, and `query`. Important symbols are `struct sample`, input globals `pid/value/flags`, output counters `total/discarded/dropped`, and ring state metrics from `bpf_ringbuf_query()`. It integrates as broad ringbuf API coverage, including the pattern of copying a reserved record into a second emitted one before discarding the original.
