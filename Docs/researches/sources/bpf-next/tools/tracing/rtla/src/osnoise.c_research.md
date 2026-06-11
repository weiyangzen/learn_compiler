# Research: sources/bpf-next/tools/tracing/rtla/src/osnoise.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/osnoise.c`
- Purpose: implements osnoise context management, tracefs/sysfs config read/write/restore, tracer startup, and command dispatch for `osnoise` and `hwnoise`.
- Important symbols/config: context refcount/flags, getters/setters for `osnoise/*` knobs, option toggles like `OSNOISE_IRQ_DISABLE` and `OSNOISE_WORKLOAD`, `osnoise_init_tool()`, `osnoise_enable()`, `osnoise_main()`.
- Dependencies/integration: uses `tracefs_instance_file_read/write`, event enablement, `trace_instance_init/destroy`, and common runtime from `common.c`.
- Risks/study notes: restore discipline is a major concern here; `osnoise_set_runtime_period()` does not explicitly validate `runtime <= new period` when both values are provided before writing, so invalid combinations may partially apply/fail in kernel-facing writes.
