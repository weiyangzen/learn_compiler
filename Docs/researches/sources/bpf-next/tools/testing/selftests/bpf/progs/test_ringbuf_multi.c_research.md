# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ringbuf_multi.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ringbuf_multi.c`
Ringbuf-in-map-in-map test: two ringbuf maps are placed in an array-of-maps and one in a hash-of-maps, then a tracepoint program selects a target ring dynamically. Important outputs are `total`, `dropped`, and `skipped`. Integration-wise it validates indirect ringbuf usage through outer maps.
