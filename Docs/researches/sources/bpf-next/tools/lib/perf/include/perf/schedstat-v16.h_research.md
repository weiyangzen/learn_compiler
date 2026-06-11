# Research: sources/bpf-next/tools/lib/perf/include/perf/schedstat-v16.h

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/schedstat-v16.h`
Same pattern as v15, but with reordered domain categories and a small naming difference in a derived metric (`newidle_lb_avg_count` here). This file is effectively a versioned schema fragment used by `event.h`; study it comparatively to understand which schedstat fields changed between versions and where downstream formatters/parsers may need version switches.
