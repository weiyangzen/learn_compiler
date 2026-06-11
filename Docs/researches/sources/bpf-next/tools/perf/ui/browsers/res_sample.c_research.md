# Research: sources/bpf-next/tools/perf/ui/browsers/res_sample.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/browsers/res_sample.c`
Purpose: popup workflow for browsing individual recorded samples by invoking `perf script` around a selected sample time range.

Important symbols/configuration: static `context_len` defaulting to `10ms`, `res_sample_config()` reading `samples.context`, `res_sample_init()`, and `res_sample_browse()`. Command generation varies by `enum rstype` (`A_NORMAL`, `A_ASM`, `A_SOURCE`) and `symbol_conf.inline_name`.

Dependencies/integration: depends on popup menus, timestamp formatting, `attr_to_script()`, `perf_exe()`, global `input_name`, and `run_script()`.

Risks: shell command is assembled as a single string piped into `less`; symbol/tid/cpu fields are interpolated directly; error handling is mostly allocation-failure based.

Study notes: this file is a bridge from UI selection to external scripting, not an in-process renderer.
