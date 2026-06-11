# Research: sources/bpf-next/tools/perf/builtin-bench.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/builtin-bench.c`
- Purpose: top-level dispatcher for `perf bench`, defining collections/subcommands and shared formatting/repeat options.
- Important symbols/config: `struct bench`, `struct collection`; benchmark tables such as `sched_benchmarks`, `internals_benchmarks`, `uprobe_benchmarks`; globals `bench_format` and `bench_repeat`; `bench_str2int()` maps `default|simple`; `run_bench()` renames the task via `prctl(PR_SET_NAME)` and invokes the chosen function; `cmd_bench()` parses common options and dispatches collection/benchmark/all.
- Dependencies: parse-options, `bench/bench.h`, locale setup, `zalloc`, `prctl`.
- Integration role: central registry tying individual benchmark implementation files into the CLI.
- Risks: `bench_repeat` is parsed and validated here but individual benchmark files shown do not consume it directly, so repeat behavior depends on implementations elsewhere; `"all"` entries rely on `fn == NULL` sentinel handling.
- Study notes: adding a new benchmark is table-driven: define `bench_<name>()`, add an entry to the relevant collection, and optionally expose the collection in `collections[]`.
