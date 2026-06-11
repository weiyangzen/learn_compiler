# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_ringbufs.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_ringbufs.c`
- Purpose: compares ring buffer and perf buffer transport paths across libbpf consumers, custom consumers, sampled notifications, back-to-back triggering, overwrite mode, and producer-only benchmarks.
- Important symbols: argument block `args`, validation `bufs_validate()`, shared trigger `bufs_trigger_batch()`, ringbuf setup `ringbuf_setup_skeleton()`, custom ringbuf parser structures, perfbuf raw callback `perfbuf_process_sample_raw()`, and four exported benches `rb-libbpf`, `rb-custom`, `pb-libbpf`, `pb-custom`.
- Dependencies/integration: uses `ringbuf_bench.skel.h`, `perfbuf_bench.skel.h`, libbpf `ring_buffer__*` and `perf_buffer__*`, Linux perf/ring-buffer mmap layouts, and the bench framework’s producer/consumer thread model.
- Risks/study notes: custom consumers intentionally duplicate libbpf/internal kernel layout knowledge (`struct perf_buffer`, ringbuf header bits, mmap protocol), so they are sensitive to ABI/layout drift. Option validation forbids several unsupported combinations; overwrite mode currently only works for producer-only ringbuf benchmarking.
