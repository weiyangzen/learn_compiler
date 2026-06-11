# Research: sources/bpf-next/tools/tracing/rtla/src/common.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/common.c`
- Purpose: shared rtla runtime: signal handling, common CLI parsing, shared config application, threshold action handling, and generic tool execution loops.
- Important symbols/config: globals `trace_inst`, `stop_tracing`, `nr_cpus`; `common_parse_options()`, `common_apply_config()`, `run_tool()`, `top_main_loop()`, `hist_main_loop()`, `common_usage()`.
- Dependencies/integration: sits between tool-specific ops (`tool_ops`) and lower-level tracing/context helpers like `enable_tracer_by_name()`, `trace_instance_start()`, `tracefs_iterate_raw_events()`, user workload dispatch, and action execution.
- Risks/study notes: `run_tool()` unconditionally calls `trace_events_destroy(&tool->record->trace, ...)`, which is a visible null-dereference risk when `tool->record` was never allocated; `common_threshold_handler()` ignores `actions_perform()` return value; signal handling uses simple `signal()` semantics.
