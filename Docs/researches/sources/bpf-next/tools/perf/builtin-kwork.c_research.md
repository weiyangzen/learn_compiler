# Research: sources/bpf-next/tools/perf/builtin-kwork.c

Source group: `group-004442-d89392ff9761`
Grouped report: `Docs/researches/groups/group-004442-d89392ff9761_research.md`

## `sources/bpf-next/tools/perf/builtin-kwork.c`
- Purpose: implements `perf kwork` for kernel work profiling across `irq`, `softirq`, `workqueue`, and `sched`, supporting `record`, `report`, `latency`, `timehist`, and `top`.
- Important symbols:
  - `cmd_kwork()` is the main dispatcher and initializes a static `struct perf_kwork`.
  - `struct sort_dimension` plus `setup_sorting()` control multi-key ordering.
  - `atom_new()` / `atom_free()` manage per-event state objects from page-based pools.
  - `work_push_atom()` / `work_pop_atom()` are the core correlation primitives for raise/entry/exit style tracepoints.
  - Class objects `kwork_irq`, `kwork_softirq`, `kwork_workqueue`, `kwork_sched` define tracepoint handlers and work identity extraction.
- Configuration:
  - Default sort orders differ by mode: runtime (`runtime,max,count`), latency (`avg,max,count`), top (`rate,runtime`).
  - Default event list is `"irq, softirq, workqueue"`; top defaults to `"sched, irq, softirq"`.
  - Optional BPF paths are compiled under `HAVE_BPF_SKEL`.
- Dependencies:
  - Uses perf session/event-handler registration, tracepoint field extraction via `evsel__intval`/`evsel__strval`, callchain APIs, symbol resolution, and libtraceevent format helpers.
  - Relies on types and helper contracts from `util/kwork.h`.
- Integration role:
  - Converts tracepoint streams into per-work aggregates (`runtime`, `latency`) or streaming views (`timehist`) and CPU/task utilization summaries (`top`).
  - `perf_kwork__check_config()` binds report mode to a `trace_kwork_handler` vtable and installs per-class tracepoint handlers into the session.
- Risks:
  - State matching is sensitive to missing or reordered tracepoints; skipped atoms are counted and reported.
  - Several work names are heap-backed (`strdup`, `machine__resolve_kernel_addr`, `evsel__softirq_name`) and lifetime assumptions depend on external cleanup not shown here.
  - `top` mode subtracts IRQ/softirq runtime from sched runtime heuristically; overlap assumptions matter.
- Study notes:
  - The clearest entry path is `cmd_kwork` -> mode-specific function -> `perf_kwork__read_events()` -> `perf_kwork__process_tracepoint_sample()`.
  - The design is class-driven: each work source defines `class_init`, `work_init`, and naming, while shared logic handles correlation and reporting.
