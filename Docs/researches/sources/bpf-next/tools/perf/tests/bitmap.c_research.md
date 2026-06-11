# Research: sources/bpf-next/tools/perf/tests/bitmap.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/bitmap.c`
- Purpose: confirms round-trip conversion between CPU-map strings and Linux bitmaps.
- Important symbols/config: `get_bitmap()` builds a bitmap from `perf_cpu_map__new()`, `test_bitmap()` prints it with `bitmap_scnprintf()`, and `NBITS` bounds the test space.
- Dependencies/integration: relies on `perf_cpu_map` iteration and kernel bitmap helpers; exposed as a simple perf test suite.
- Risks/study notes: coverage is formatting-focused and bounded to `NBITS=100`; good quick reference for how perf CPU maps are projected into generic kernel bitmaps.
