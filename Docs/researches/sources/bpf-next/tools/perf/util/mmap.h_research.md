# Research: sources/bpf-next/tools/perf/util/mmap.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/mmap.h`
- Purpose: declares perf mmap wrapper structures and APIs.
- Important symbols: `struct mmap` embeds `struct perf_mmap`, `auxtrace_mmap`, optional AIO state, `affinity_mask`, compressed staging buffer pointer, and associated file/zstd state; `struct mmap_params` carries perf/auxtrace/AIO/compression settings.
- Dependencies/integration: imports `<internal/mmap.h>`, auxtrace, compression, AIO, and CPU-map types.
- Risks/study notes: layout varies with `HAVE_AIO_SUPPORT`; callers must pair `mmap__mmap`/`mmap__munmap` and treat `affinity_mask.bits` as owned heap memory.
