# Research: sources/bpf-next/tools/perf/util/trace-event-parse.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/trace-event-parse.c`
Wraps libtraceevent parsing helpers and adds perf-specific utilities for common fields, pretty-printing, task-state parsing, printk/cmdline table ingestion, and symbolic flag evaluation. Important symbols are `common_*`, `raw_field_value`, `event_format__fprintf`, `parse_task_states`, `parse_ftrace_printk`, `parse_saved_cmdline`, and `eval_flag`. Dependencies are `tep_*` types/functions and trace-event format ASTs; integration role is decoding/formatting support once tracing metadata is loaded. Risk is mostly cached-offset assumptions for “common” fields and the limited hardcoded flag table in `eval_flag()`.
