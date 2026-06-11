# Research: sources/bpf-next/tools/perf/builtin-top.c

Source group: `group-004445-7f929a6dda50`
Grouped report: `Docs/researches/groups/group-004445-7f929a6dda50_research.md`

## `sources/bpf-next/tools/perf/builtin-top.c`
- Purpose: implements `perf top`, a live sampling profiler with stdio/TUI display, symbol aggregation, optional annotation, callchains, branch history, and side-band BPF/cgroup/namespace metadata handling.
- Important symbols/configuration: `struct perf_top` is the central runtime object; `cmd_top()` parses an extensive option surface for events, maps, symbol filtering, UI mode, callchains, branch stacks, overwrite ring buffers, cgroups, namespaces, and annotation tools (`objdump`, `addr2line`, disassembler style).
- Data path: `perf_top__start_counters()` configures/open/mmap’s events; `perf_top__mmap_read()` drains ring buffers into `ordered_events`; `process_thread()` flushes queued events through `deliver_event()`; `deliver_event()` parses samples, classifies host/guest/user/kernel context, updates loss/drop counters, and routes samples to `perf_event__process_sample()`.
- Histogram/annotation integration: `perf_event__process_sample()` resolves sample addresses into `addr_location`, updates hists via `hist_entry_iter__add`, warns about missing kernel symbols/vmlinux, and optionally accumulates precise-IP annotation data via `perf_top__record_precise_ip`; display refresh uses `perf_top__resort_hists()` and `perf_top__print_sym_table()`.
- UI/control flow: there are separate display threads for stdio and TUI, both interacting with live histogram state and supporting runtime key commands for delay, entry count, active event, filters, symbol annotation, symbol hiding, and zeroing behavior.
- Dependencies: tightly coupled to perf core subsystems (`session`, `machine`, `hists`, `annotate`, `ordered-events`, `mmap`, `callchain`, `sort`, `evswitch`, browser/TUI code) plus kernel symbol resolution and optional BPF side-band support.
- Risks: concurrency is the main complexity here; mmap reading, ordered-event processing, histogram mutation, and UI rendering happen across threads and rely on hist/annotation locks. Overwrite-mode compatibility is fragile enough to need `perf_top__overwrite_check()` and fallback logic. Event dropping in `should_drop()` trades fidelity for UI freshness, so “too slow” conditions materially change results.
- Study notes: trace execution from `cmd_top()` into `__cmd_top()`, then follow three loops: counter setup, mmap ingestion, and display refresh. If you need to understand correctness, focus on `deliver_event()` and `perf_event__process_sample()`; if you need UX behavior, focus on `display_thread*()` and `perf_top__handle_keypress()`.
