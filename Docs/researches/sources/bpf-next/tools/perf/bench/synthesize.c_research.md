# Research: sources/bpf-next/tools/perf/bench/synthesize.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/bench/synthesize.c`
- Purpose: benchmarks perf synthetic event generation, especially thread-map synthesis at session startup.
- Important symbols: `min_threads`, `max_threads`, `single_iterations`, `multi_iterations`, `run_st`, `run_mt`; `event_count` atomic; `process_synthesized_event()` counts generated events; `do_run_single_threaded()` and `do_run_multi_threaded()` time `__machine__synthesize_threads(...)`.
- Dependencies: perf session/environment/tool abstractions, synthetic event code, thread maps, targets, stats helpers, atomic ops.
- Integration role: `perf bench internals synthesize`; directly exercises perf’s userspace synthesis machinery rather than kernel recording.
- Risks: multi-threaded mode recreates a session every iteration, so measurements include session allocation overhead; `max_threads` defaults to online CPU count only at runtime; averages depend on event count being nonzero, but there is no explicit zero guard before dividing `time_average / event_average`.
- Study notes: single-threaded mode synthesizes against `pid=self`; multi-threaded mode instead targets `cpu_list="0"` and varies the number of synthesis worker threads through perf’s internal threading mode toggles.
