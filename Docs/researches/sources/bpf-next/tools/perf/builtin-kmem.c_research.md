# Research: sources/bpf-next/tools/perf/builtin-kmem.c

Source group: `group-004441-a214a0daa8d2`
Grouped report: `Docs/researches/groups/group-004441-a214a0daa8d2_research.md`

## `sources/bpf-next/tools/perf/builtin-kmem.c`
- Purpose: implements `perf kmem`, with `record` and `stat` subcommands for slab allocator and page allocator tracepoint analysis, including fragmentation, ping-pong, callsite attribution, and page/GFP summaries.
- Important symbols/config:
  - Global mode flags choose slab vs page analysis, per-allocation vs per-caller views, live-page mode, raw IP output, and time filtering.
  - Slab path tracks `struct alloc_stat` in RB trees keyed by allocation pointer and caller.
  - Page path tracks `struct page_stat` in multiple RB trees for live pages, aggregated allocs, and per-caller summaries.
  - Sorting is data-driven via `struct sort_dimension` lists parsed from `--sort`.
- Dependencies/integration:
  - Uses `perf_session__set_tracepoints_handlers()` to attach typed handlers to `kmem:*` tracepoints.
  - Page callsite attribution depends on callchain support and kernel symbol maps; `find_callsite()` skips internal allocation helpers discovered by regex over kernel symbols.
  - GFP flag decoding uses trace-event printing (`tep_print_event`) and caches compact/human-readable strings.
- Main flows:
  - `__cmd_record()` shells out to `cmd_record()` with the needed tracepoints and `-g` for page mode.
  - `process_sample_event()` routes matching samples to slab/page handlers after optional time filtering.
  - `sort_result()` drains accumulation RB trees into sorted RB trees for reporting.
  - Summary/report printers emit allocator-specific totals plus top-N tables.
- Risks:
  - Extensive global mutable state makes repeated or mixed-mode reasoning harder.
  - Page analysis depends on matching alloc/free events and may show “nomatch” noise when traces are incomplete.
  - Callsite recovery relies on callchain resolution quality and a regex-based allocation-function skip list.
  - GFP decoding parses pretty-printed trace output, which is not a stable machine-oriented interface.
- Study notes:
  - Separate the slab and page pipelines mentally; they share reporting patterns but use different keys, totals, and semantics.
  - Good functions to anchor on: `evsel__process_alloc_event()`, `evsel__process_page_alloc_event()`, `find_callsite()`, `sort_result()`, and the summary printers.
