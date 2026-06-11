# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ringbuf.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ringbuf.c`
- Purpose: broad ring-buffer API test suite covering mmap protections, polling/consumption, wakeup modes, direct ring introspection, consume batching, key-as-record use, write rejection, and overwrite mode accounting.
- Key symbols/config: global `ringbuf`, sample callback `process_sample()`, helpers `trigger_samples()`/`poll_thread()`, and subtests `ringbuf_subtest`, `ringbuf_n_subtest`, `ringbuf_map_key_subtest`, `ringbuf_write_subtest`, `ringbuf_overwrite_mode_subtest`. It checks BPF-side counters (`dropped`, `total`, `discarded`, positions, flags) and libbpf ring APIs (`ring__*`, `ring_buffer__*`).
- Dependencies/integration: multiple local skeletons (`test_ringbuf*.lskel.h`), `mmap/mremap/mprotect`, pthreads, syscalls to trigger BPF, `BPF_RB_NO_WAKEUP` and `BPF_RB_FORCE_WAKEUP`.
- Risks/study notes: very stateful and timing-sensitive, especially background poll/wakeup tests. It is the main host-side reference for ringbuf mmap ABI and user-space consumption semantics.
