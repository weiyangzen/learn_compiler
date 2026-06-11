# Research: sources/bpf-next/tools/perf/util/synthetic-events.c

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/synthetic-events.c`
- Purpose: synthesizes perf metadata/events from live system state and existing perf structures: comm/fork/namespaces, mmaps, modules, CPU/thread maps, stat events, feature records, build-id mmaps, cgroups, schedstat, and generic samples.
- Important symbols/config: `proc_map_timeout`, `perf_tool__process_synth_event()`, `perf_event__synthesize_mmap_events()`, `perf_event__synthesize_threads()`, `perf_event__synthesize_kernel_mmap()`, `perf_event__synthesize_cpu_map()`, `perf_event__synthesize_sample()`, `perf_event__synthesize_features()`, `parse_synth_opt()`.
- Dependencies: nearly every perf runtime subsystem: machines/maps/dsos/evlists/evsels/build-id/session/namespace/cgroup helpers, procfs/sysfs parsing, pthreads, and perf record layout definitions.
- Integration role: builds the synthetic event stream consumed by perf recording/reporting when kernel/user metadata must be reconstructed rather than read directly from a file.
- Risks: extensive live `/proc` parsing with race windows; many size/alignment calculations must match perf ABI exactly; multithreaded thread synthesis increases complexity; behavior depends on capabilities and namespace visibility.
- Study notes: event construction follows perf record wire formats closely, including trailing id samples and aligned variable-length payloads; several paths opportunistically read build-id and embed it into synthesized MMAP2 records.
