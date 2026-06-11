# Research: sources/bpf-next/tools/perf/util/trace-event-info.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/trace-event-info.c`
Serializes tracing metadata into the perf tracing-data payload: header files, selected event formats, ftrace metadata, placeholder kallsyms payload, printk formats, and saved cmdlines. Important flow is `tracing_data_get()`/`tracing_data_put()` plus helpers that resolve tracepoint IDs/names and build the selected tracepoint path list from `evsel` attrs. Dependencies include tracingfs/debugfs layout, `tracepoint.h` iteration macros, temp-file handling, and raw file I/O; this file is part of the perf.data side-channel for tracepoint decoding. Risks are heavy reliance on filesystem conventions and partial-write/error-path complexity.
