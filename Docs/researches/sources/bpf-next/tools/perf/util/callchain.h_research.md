# Research: sources/bpf-next/tools/perf/util/callchain.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/callchain.h`
- Purpose: declares the public ABI for perf callchain handling, including data structures for nodes, roots, cursor streams, display parameters, and formatting helpers.
- Important symbols/config: `struct callchain_param`, `struct callchain_node`, `struct callchain_root`, `struct callchain_list`, `struct callchain_cursor[_node]`; enums for record mode, chain mode/order/key/value; help-string macros for CLI text.
- Dependencies: includes `map_symbol.h`, `branch.h`, Linux list/rbtree types, and forward declarations for `thread`, `evsel`, `hist_entry`, `record_opts`, `perf_sample`.
- Integration role: shared contract between sampling, symbolization, hist/report code, and architecture hooks like `arch_skip_callchain_idx` / `arch__add_leaf_frame_record_opts`.
- Risks: several inline helpers assume initialized structures; `callchain_cursor_snapshot` is shallow and intentionally reuses storage; ABI consumers must honor ownership rules around `map_symbol` references and TLS cursor reuse.
- Study notes: `callchain_init`, `callchain_cumul_hits`, and `callchain_cumul_counts` encode invariants used throughout `callchain.c`. `branch_callstack` and `value` fields explain report formatting behavior.
