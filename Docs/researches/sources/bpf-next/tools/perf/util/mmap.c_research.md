# Research: sources/bpf-next/tools/perf/util/mmap.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/mmap.c`
- Purpose: wraps perf ring-buffer mmap setup/teardown, optional AIO/compression staging buffers, auxtrace mmap hooks, and affinity-mask construction.
- Important symbols: `mmap__mmap_len`, `mmap__mmap`, `mmap__munmap`, `perf_mmap__push`, AIO helpers (`perf_mmap__aio_*`), weak auxtrace hooks, and `mmap_cpu_mask__scnprintf`.
- Dependencies/integration: sits between generic `perf_mmap` core, optional `libnuma`/AIO, auxtrace backends, zstd compression, and CPU topology helpers (`cpu__get_node`, `cpu_map__online`).
- Risks/study notes: multiple feature-gated code paths can diverge in behavior; error unwinding is partial and relies on caller cleanup; NUMA binding and auxiliary mmap setup can fail after the main ring buffer exists; `perf_mmap__push` handles wraparound manually and is sensitive to head/start/end invariants.
