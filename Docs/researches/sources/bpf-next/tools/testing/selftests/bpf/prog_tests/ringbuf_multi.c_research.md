# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ringbuf_multi.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ringbuf_multi.c`
- Purpose: validates multi-ring `ring_buffer` aggregation and dynamic ring addition, including ringbuf-in-map setup.
- Key symbols/config: `process_sample()` expects seq `0` on ring 1 and seq `1` on ring 2; `test_ringbuf_multi()` resizes `ringbuf1` pre-load, creates a ringbuf prototype map, sets it as inner map for `ringbuf_hash`, adds `ringbuf2` with `ring_buffer__add()`, then triggers ring-targeted samples.
- Dependencies/integration: `test_ringbuf_multi.skel.h`, `bpf_map__set_inner_map_fd()`, libbpf ring aggregation APIs, `epoll`-backed poll path via `ring_buffer__poll()`.
- Risks/study notes: checks that previously obtained `struct ring *` pointers remain valid after `ring_buffer__add()`, which is an API-contract detail worth noting.
