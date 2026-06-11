# Research: sources/bpf-next/tools/perf/util/trace-event-read.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/trace-event-read.c`
Reads the serialized tracing-data payload back from a perf data stream, reconstructing a `tep_handle` configuration and optional printk/cmdline registries. Core flow is `trace_report()`: validate magic/version, set endian/word/page size, then read header/ftrace/event metadata and optional saved-cmdline blocks. Dependencies are the writer’s binary format from `trace-event-info.c`, libtraceevent parsers, and optional “repipe” mode that mirrors bytes to stdout. Main risk is format fragility: the code is tightly coupled to the writer’s field order and size conventions.
