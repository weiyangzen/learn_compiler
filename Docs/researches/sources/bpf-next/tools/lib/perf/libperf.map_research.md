# Research: sources/bpf-next/tools/lib/perf/libperf.map

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/libperf.map`
ELF symbol version script exporting the intended `LIBPERF_0.0.1` ABI and hiding everything else via `local: *;`. This is the hard public ABI boundary for libperf; study it together with headers to see which APIs are stable/exported, and note any mismatch risk if a header declaration is added without updating the map.
