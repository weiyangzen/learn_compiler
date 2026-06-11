# Research: sources/bpf-next/tools/perf/util/iostat.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/iostat.h`
Declares the iostat mode enum, callback typedef, global mode, and operational hooks used by perf stat/iostat flows. Dependencies show intended consumers: parse-options, stat config/output, event parsing, and evlist. The API shape makes iostat an optional extension layer over generic perf stat. Risk is low; the most important contract is that callers tolerate unsupported returns from weak defaults.
