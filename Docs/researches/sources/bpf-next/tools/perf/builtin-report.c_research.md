# Research: sources/bpf-next/tools/perf/builtin-report.c

Source group: `group-004443-0bc21cbc2051`
Grouped report: `Docs/researches/groups/group-004443-0bc21cbc2051_research.md`

## `sources/bpf-next/tools/perf/builtin-report.c`
Purpose: implements `perf report`, turning `perf.data` into aggregated histograms, callchains, branch/memory/block reports, task/mmap listings, or stats-only output across stdio/TUI/GTK frontends.

Important symbols/configuration:
- Main state is `struct report`, holding UI mode, histogram thresholds, time/cpu filters, branch/memory/latency flags, totals, and block-report data.
- Main flow is `cmd_report()` -> session/tool setup -> `__cmd_report()` -> `perf_session__process_events()` -> histogram collapse/resort -> browser/output.
- Event handlers include `process_sample_event()`, `process_read_event()`, `process_feature_event()`, `count_sample_event()`, and `count_lost_samples_event()`.
- Histogram population is driven through `hist_entry_iter` callbacks: `hist_iter__report_callback()` and `hist_iter__branch_callback()`.
- Mode selection is dynamic: branch mode (`SORT_MODE__BRANCH`), memory mode (`SORT_MODE__MEMORY`), tasks/mmaps mode, stats mode, header-only mode, total-cycles block mode, and ordered vs unordered raw trace.
- Config keys in `report__config()` include `report.group`, `report.percent-limit`, `report.children`, `report.queue-size`, `report.sort_order`, and `report.skip-empty`.

Dependencies:
- Depends on the same perf core libraries as record, but especially histogram/sort/annotation subsystems: `hists`, `sort`, `annotate`, `srcline`, `branch`, `mem-events`, `block-info`, `evswitch`, and UI backends.
- Uses `perf_session` as the reader/decoder and leans on feature/header processing for sample-type reconstruction, AUX decode setup, and branch/callchain availability.
- Optional frontend/tooling dependencies: S-Lang/GTK, zstd decompression, libtraceevent, DWARF-backed data-type annotation.

Integration role:
- This is the primary consumer of the file format produced by `builtin-record.c`. It interprets header features, sample types, synthesized events, branch/AUX payloads, and lost-sample records, then projects them into user-visible reports and browsing interfaces.

Risks:
- Behavior is heavily conditional on recorded sample bits; `report__setup_sample_type()` contains many compatibility checks and silent fallbacks, so missing record-time options can radically change output.
- Multiple mutually interacting modes exist (`branch`, `branch-history`, `mem-mode`, hierarchy, latency, disable-order, total-cycles); invalid combinations are only partially enforced.
- The file mixes event decoding, aggregation, annotation enablement, and UI routing, so reasoning about side effects is nontrivial.
- Task tree ordering (`task_list_cmp`) repeatedly resolves parent threads and must handle missing ancestry; odd or incomplete thread metadata can degrade output quality.
- TUI reload / input switching path re-enters setup with partially preserved globals (`sort_order`, callchain config), which is subtle.

Study notes:
- Read `cmd_report()` first to understand option-to-mode mapping, then `report__setup_sample_type()`, `process_sample_event()`, `report__collapse_hists()`, and `report__browse_hists()`.
- A useful mental model is a 3-stage pipeline: decode events into `session` state, accumulate per-evsel `hists`, then collapse/resort/render.
- If investigating wrong output, first verify the record-time sample bits and header features, because most report limitations originate from missing data rather than report-side logic.
