# Research: sources/bpf-next/tools/perf/builtin-ftrace.c

Source group: `group-004441-a214a0daa8d2`
Grouped report: `Docs/researches/groups/group-004441-a214a0daa8d2_research.md`

## `sources/bpf-next/tools/perf/builtin-ftrace.c`
- Purpose: implements `perf ftrace` with three modes: live trace streaming, latency histogramming, and function profiling on top of kernel ftrace infrastructure.
- Important symbols/config:
  - Global lifecycle flags: `done`, `workload_exec_errno`, and `latency_stats`.
  - `tracing_instance` stores a per-run tracing instance directory under `tracefs/instances`.
  - `struct perf_ftrace` fields are consumed throughout for filter lists, graph/function options, buffer sizes, histogram bounds, BPF mode, and workload target selection.
  - Subcommands are selected by `enum perf_ftrace_subcommand` in `cmd_ftrace()`.
- Dependencies/integration:
  - Talks directly to tracefs files via helpers like `write_tracing_file()`, `get_tracing_instance_file()`, `read_tracing_file_by_line()`.
  - Uses perf target/evlist helpers to launch or attach to workloads.
  - Can delegate latency measurement to BPF helpers (`perf_ftrace__latency_*_bpf`) when enabled.
  - Signal handlers coordinate workload lifecycle and stream termination.
- Main flows:
  - Trace mode: `__cmd_ftrace()` resets tracefs state, configures filters/options, starts tracing, streams `trace_pipe`, then shuts tracing off.
  - Latency mode: `prepare_func_latency()` + `make_histogram()` parse `function_graph` text output into bucket counts and summary stats.
  - Profile mode: `parse_func_duration()` extracts per-function durations from graph output and aggregates them in a `hashmap`.
- Risks:
  - Direct tracefs file writes make error handling environment-sensitive; partial configuration failures can leave kernel tracing state dirty until reset.
  - `__write_tracing_file()` appears to `strdup(val)` and then write `val_copy[size] = '\n'`, which writes past the allocated buffer; that is a notable memory bug.
  - Text parsing of trace output (`make_histogram`, `parse_func_duration`) is format-dependent and fragile against kernel output changes.
  - Event-pair latency mode requires BPF; validation is present but feature combinations remain complex.
- Study notes:
  - Best read as three separate tools sharing setup/cleanup primitives.
  - The tracefs abstraction helpers and option setters are the core reusable layer; subcommands mostly orchestrate them.
