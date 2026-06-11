# Research: sources/bpf-next/tools/perf/builtin-data.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/builtin-data.c`
- Purpose: implements `perf data convert`, converting perf data into JSON or, when built with support, CTF.
- Important symbols/config: `to_json`, `to_ctf`, `struct perf_data_convert_opts opts`; `cmd_data_convert()` parses options, enforces exactly one output format, and calls `bt_convert__perf2json()` or `bt_convert__perf2ctf()`; `cmd_data()` is a small subcommand dispatcher currently exposing only `convert`.
- Dependencies: parse-options subcommand support, `data-convert.h`, optional libbabeltrace/libtraceevent build flags.
- Integration role: bridge from perf’s native data format to external analysis/trace ecosystems.
- Risks: `data_options` is reused in both top-level and subcommand parsing, so option handling is centralized but slightly non-obvious; CTF path is compile-time gated and otherwise only emits an explanatory error.
- Study notes: `opts.all` and `opts.time_str` indicate conversion can be filtered to subsets of events/time ranges without changing the main dispatch logic.
