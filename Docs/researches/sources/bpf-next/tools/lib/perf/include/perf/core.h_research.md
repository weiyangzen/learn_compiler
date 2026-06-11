# Research: sources/bpf-next/tools/lib/perf/include/perf/core.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/core.h`
- Purpose: public core libperf API for initialization and logging.
- Important symbols: `LIBPERF_API`, `enum libperf_print_level`, `libperf_print_fn_t`, `libperf_init()`.
- Integration role: consumer-facing entry point to install a print callback and initialize library globals.
- Study notes: print levels include multiple debug granularities; symbol visibility defaults to exported unless caller overrides `LIBPERF_API`.
