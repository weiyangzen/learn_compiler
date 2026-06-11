# Research: sources/bpf-next/tools/perf/ui/browsers/hists.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/browsers/hists.c`
Purpose: main TUI histogram browser for `perf report`/`perf top`/block views. It renders `struct hists` entries, headers, callchains, hierarchy mode, popup actions, filtering, annotation hooks, script launching, dump-to-file, and event-selection navigation.

Important symbols/configuration: `struct hist_browser`, `hist_browser__run`, `hist_browser__refresh`, `hist_browser__toggle_fold`, `hist_browser__update_percent_limit`, `evsel__hists_browse`, `evlist__tui_browse_hists`; behavior is heavily gated by globals such as `symbol_conf.*`, `callchain_param.*`, `verbose`, `sort__mode`, `sort_order`, `input_name`. It also installs colored HPP renderers via `hist_browser__init_hpp()`.

Dependencies/integration: depends on UI browser primitives (`ui_browser__*`), histogram/model types (`hist_entry`, `hists`, `evsel`, `thread`, `map_symbol`, `branch_info`), annotation/data-type tools, popup helpline/status, and scripting/sample-context helpers. It is the central TUI integration point between perf data structures and interactive browsing.

Risks: state is spread across `he_selection`, `selection`, `row_offset`, fold counts, `nr_*_entries`, and external globals, so off-by-one or stale-count bugs are easy; many codepaths allocate strings with `asprintf`; popup option arrays are fixed-size (`MAX_OPTIONS 16`); file switching scans only first 32 files; command/script execution paths build shell strings directly.

Study notes: separate mental models for standard vs hierarchy mode, and for callchain modes (`GRAPH_*`, `FLAT`, `FOLDED`). The folding/counting helpers and `ui_browser__hists_seek()` are the hardest parts because they synchronize tree structure with screen rows.
