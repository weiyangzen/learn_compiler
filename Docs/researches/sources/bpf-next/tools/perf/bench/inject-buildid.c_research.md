# Research: sources/bpf-next/tools/perf/bench/inject-buildid.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/inject-buildid.c`
- Purpose: benchmarks `perf inject -b` and `perf inject -b --buildid-all` by synthesizing perf stream records, feeding them through a child process, and measuring time/RSS.
- Important symbols/configuration: DSO collection via `nftw()`/`filename__read_build_id()`, synthetic event emitters (`synthesize_attr/fork/mmap/sample/flush`), child setup in `setup_injection()`, and loop driver `do_inject_loop()`.
- Dependencies/integration/risks: depends on `main()` being callable as perf inject, on `/usr/lib` DSO availability, and on exact perf record layouts/sample-id header math; `add_dso()` returning `1` to stop `nftw()` is intentional but easy to mistake for error flow.
