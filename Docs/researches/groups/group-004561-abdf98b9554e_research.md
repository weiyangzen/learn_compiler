## `sources/bpf-next/tools/perf/util/sort.c`
- Purpose: central registry and implementation of `perf` histogram sort/output dimensions. It defines per-column compare, collapse, render, filter, and init hooks, then wires them into `perf_hpp_list` setup for `--sort` and `--fields`.
- Important symbols/config: global defaults such as `default_sort_order`, `default_mem_sort_order`, `sort_order`, `field_order`, `sort__mode`, `chk_double_cl`, `parent_pattern`; core types are `struct sort_entry`, `struct sort_dimension`, `struct hpp_dimension`, `struct hpp_sort_entry`; tables `common_sort_dimensions`, `bstack_sort_dimensions`, `memory_sort_dimensions`, `hpp_sort_dimensions` drive token-to-column resolution.
- Dependencies/integration: heavily coupled to `hist_entry`, `hists`, `perf_hpp_fmt/list`, `evlist/evsel`, symbol/DSO/map layers, branch-stack data, memory latency metadata, tracepoint pretty-printing via `libtraceevent`, and srcline/type annotation helpers. `setup_sorting()` is the main integration point that parses user sort/field strings, adds defaults, allocates HPP columns, and appends sort keys/output fields.
- Risks/study notes: this file mixes UI policy, parsing, and data formatting, so behavior changes can ripple widely. Many comparators subtract unsigned fields into signed results, which is simple but worth checking for overflow/ordering edge cases. Several paths lazily allocate/cache strings (`srcline`, trace output, dynamic field strings), so lifecycle and repeated-call cost matter. Branch/memory/tracepoint keys are mode-gated; invalid combinations deliberately fail during setup.

## `sources/bpf-next/tools/perf/util/sort.h`
- Purpose: public interface for the sorting subsystem used by perf report/top/diff style consumers.
- Important symbols/config: exposes globals like `parent_regex`, `sort_order`, `field_order`, `parent_pattern`, `sort__mode`, `chk_double_cl`; declares `enum sort_mode`, `enum sort_type`, and `struct sort_entry`.
- Dependencies/integration: includes `hist.h` because sort hooks operate on `struct hist_entry`; consumers call `setup_sorting()`, `reset_output_field()`, `sort_dimension__add()`, `output_field_add()`, and helper comparators like `_sort__sym_cmp()`.
- Risks/study notes: `enum sort_type` ordering must stay aligned with the dimension arrays in `sort.c`, especially the branch/memory offset markers `__SORT_BRANCH_STACK` and `__SORT_MEMORY_MODE`.

## `sources/bpf-next/tools/perf/util/spark.c`
- Purpose: renders a compact sparkline string for a sequence of unsigned values.
- Important symbols/config: `SPARK_SHIFT` scales values into the `ticks[NUM_SPARKS]` lookup; `print_spark()` computes min/max, derives a bucket width `f`, and appends UTF-8 block characters with `scnprintf`.
- Dependencies/integration: depends only on `spark.h`, `linux/kernel.h`, and standard limits; it is a standalone formatting helper for UI/reporting code.
- Risks/study notes: output width is byte-based, not glyph-column-aware; the spark characters are multibyte UTF-8. If all values are equal, `f` is clamped to `1`, so all positions render the lowest bucket rather than a special flat marker.

## `sources/bpf-next/tools/perf/util/spark.h`
- Purpose: tiny public header for sparkline rendering.
- Important symbols/config: `NUM_SPARKS` is fixed at `8`; `print_spark()` writes into a caller-owned buffer.
- Dependencies/integration: used by presentation code that wants inline trend visualization without owning rendering details.
- Risks/study notes: callers must size buffers for multibyte UTF-8 output, not just `numval` characters.

## `sources/bpf-next/tools/perf/util/srccode.c`
- Purpose: caches mmap’d source files and provides random access to individual source lines.
- Important symbols/config: `struct srcfile` stores filename, mmap, line-start table, and cache links; limits are `MAXSRCCACHE`, `MAXSRCFILES`, `SRC_HTAB_SZ`; `find_sourceline()` returns a non-NUL-terminated line slice and length.
- Dependencies/integration: uses Linux hash/list primitives, `page_size`, `str_hash`, and `pr_debug`; integrates beneath source display code that already knows filename+line.
- Risks/study notes: `find_sourceline()` assumes newline exists when computing `p - l`; last-line-without-newline handling depends on `memchr` result and merits scrutiny. `find_srcfile()` leaks an `fd` if `open()` succeeds but `fstat()` fails. Cache eviction is simple LRU-by-list-tail.

## `sources/bpf-next/tools/perf/util/srccode.h`
- Purpose: public API for lightweight source-file line lookup state.
- Important symbols/config: `struct srccode_state` tracks current file/line; `srccode_state_init()` zeroes it; `find_sourceline()` exposes the core line-slice lookup.
- Dependencies/integration: consumers are expected to pair state init/free and call into `srccode.c` for actual file access.
- Risks/study notes: the header declares `srccode_state_free()` but this implementation subset does not show it, so ownership details for `srcfile` strings are outside this prompt.

## `sources/bpf-next/tools/perf/util/srcline.c`
- Purpose: resolves instruction addresses to `file:line` strings and inline frame lists, with backend fallback and per-DSO failure throttling.
- Important symbols/config: `srcline_full_filename`, `srcline__unknown`, `A2L_FAIL_LIMIT`; helpers include `srcline_from_fileline()`, `new_inline_sym()`, backend dispatcher `addr2line()`, public `get_srcline()`, `get_srcline_split()`, and RB-tree caches for srclines/inlines.
- Dependencies/integration: depends on DSO/symbol abstractions plus multiple optional backends (`libdw`, LLVM, libbfd, external `addr2line`). `__get_srcline()` is consumed by sort/annotation code; inline-node functions support callchain or annotation views.
- Risks/study notes: failure accounting mutates DSO state and can permanently disable srcline lookup after repeated misses. Ownership is subtle: some strings are heap-owned, `SRCLINE_UNKNOWN` is a shared sentinel, and inline symbols may alias the real symbol or a synthetic one depending on `new_inline_sym()`.

## `sources/bpf-next/tools/perf/util/srcline.h`
- Purpose: exported contract for srcline lookup, caching trees, and inline frame lists.
- Important symbols/config: `SRCLINE_UNKNOWN`, `MAX_INLINE_NEST`, `struct inline_list`, `struct inline_node`, plus APIs for srcline tree insertion/find/delete and inline tree insertion/find/delete.
- Dependencies/integration: bridges DSO/symbol layers to callers that cache resolved source metadata in RB trees.
- Risks/study notes: comments explicitly assign ownership transfer on tree insertion; callers must respect `zfree_srcline()` semantics because not every returned string is heap memory.

## `sources/bpf-next/tools/perf/util/stat-display.c`
- Purpose: formatting/output engine for `perf stat`, covering standard text, CSV, and JSON, with support for aggregation modes, interval output, cgroups, metric-only mode, and iostat integration.
- Important symbols/config: width constants (`MGROUP_LEN`, `METRIC_LEN`, etc.), aggregation label tables (`aggr_header_lens/csv/std`), `struct outstate`, and a large set of `print_*` helpers culminating in `evlist__print_counters()`.
- Dependencies/integration: consumes `perf_stat_config`, `evlist/evsel`, aggregation maps, metric printers from `stat-shadow.c`, cgroup support, hybrid PMU detection, and iostat hooks. It is the final presentation layer after counters and metrics are computed.
- Risks/study notes: logic branches heavily on `csv_output`, `json_output`, `metric_only`, and aggregation mode, so format regressions are easy to introduce. Output alignment is manual and duplicated across modes. Several functions depend on side effects in `outstate` (`first`, `newline`, `csv_col_pad`), making call order significant.

## `sources/bpf-next/tools/perf/util/stat-shadow.c`
- Purpose: computes and prints derived perf metrics (“shadow stats”) from raw event counts using metric expressions and metricgroup metadata.
- Important symbols/config: `prepare_metric()` loads expression variables from event stats; `generic_metric()` evaluates `metric_expr` and `metric_threshold`; `perf_stat__print_shadow_stats_metricgroup()` iterates grouped metrics; `perf_stat__skip_metric_event()` suppresses non-driving events in default metricgroups.
- Dependencies/integration: depends on expression parsing (`expr`), metricgroup lookup, PMU metadata and scaling, evlist traversal, cgroups, iostat, and `perf_stat_output_ctx` callbacks from `stat-display.c`.
- Risks/study notes: event-to-metric binding has special cases for tool PMUs and uncore aliasing; wrong `aggr_idx` selection would silently skew derived metrics. Unsupported or non-running events become `NAN`, which is intentional to avoid misleading zeroes. Header printing caches `last_name`/`last_pmu` statically, so behavior is stateful across calls.

## `sources/bpf-next/tools/perf/util/stat.c`
- Purpose: core statistics accumulation and aggregation layer for `perf stat`, including per-run stats, per-aggregation counts, counter merging, per-package filtering, and stat-event record ingestion.
- Important symbols/config: Welford-style helpers `update_stats()`, `avg_stats()`, `stddev_stats()`; allocation/reset/free paths for `perf_stat_evsel` and `perf_stat_aggr`; `perf_stat_process_counter()` aggregates scaled counts; `perf_stat_merge_counters()` merges aliases; `perf_event__process_stat_event()` loads stat records into `evsel->counts`.
- Dependencies/integration: relies on `evsel/evlist`, count storage, CPU/thread maps, aggregation IDs, hybrid/uncore alias handling, and session event decoding. `stat-display.c` consumes the populated `stats/aggr` structures later.
- Risks/study notes: per-package dedup uses a hashmap keyed by `(die,socket)` and ignores non-running samples, which is correct but easy to break. Aggregation failure propagation intentionally zeroes a whole bucket for consistent interval output. `stddev_stats()` returns standard error of the mean, not raw sample standard deviation.

## `sources/bpf-next/tools/perf/util/stat.h`
- Purpose: shared types and APIs for perf stat collection, aggregation, metric printing, and event formatting.
- Important symbols/config: `struct stats`, `struct perf_stat_aggr`, `struct perf_stat_evsel`, `enum aggr_mode`, `struct perf_stat_config`, `enum metric_threshold_classify`, and `struct perf_stat_output_ctx`.
- Dependencies/integration: ties together cpumap/counts types, event lists/selectors, target/session/event interfaces, and display callbacks.
- Risks/study notes: `perf_stat_config` is a large cross-cutting control structure; changes here affect collection, formatting, metric evaluation, iostat, and aggregation behavior simultaneously.

## `sources/bpf-next/tools/perf/util/strbuf.c`
- Purpose: dynamic string/buffer utility with overflow-aware growth, printf-style append, detach, and FD read helpers.
- Important symbols/config: global `strbuf_slopbuf` sentinel allows zero-allocation empty buffers; core APIs are `strbuf_init()`, `strbuf_release()`, `strbuf_detach()`, `strbuf_grow()`, `strbuf_add[ch/f]()`, and `strbuf_read()`.
- Dependencies/integration: uses `alloc_nr`, `zfree`, `realloc`, `vsnprintf`, and unistd `read`; used throughout perf for safe incremental string construction.
- Risks/study notes: `strbuf_addv()` correctly retries after growth using a copied `va_list`. `strbuf_read()` rolls back to the old length on read error, which is useful but means partial data is discarded by design.

## `sources/bpf-next/tools/perf/util/strbuf.h`
- Purpose: public API and invariants for the `strbuf` helper.
- Important symbols/config: `struct strbuf`, `STRBUF_INIT`, inline helpers `strbuf_avail()`, `strbuf_setlen()`, `strbuf_addstr()`, and printf attribute annotation on `strbuf_addf()`.
- Dependencies/integration: intended as a general utility for arbitrary binary/string accumulation while preserving a trailing NUL.
- Risks/study notes: header comments matter here: callers may write directly into spare capacity only if they follow `strbuf_grow()` with `strbuf_setlen()`.

## `sources/bpf-next/tools/perf/util/stream.c`
- Purpose: extracts and compares the hottest callchain “streams” across evsels/perf data sets, then reports matched and unmatched hot chains.
- Important symbols/config: `evlist__create_streams()` allocates per-evsel stream sets; `init_hot_callchain()` and `evsel_streams__set_hot_cnode()` keep top-N by `cnode->hit`; `evsel_streams__match()` links equivalent hot callchains; reporting is via `evsel_streams__report()`.
- Dependencies/integration: built on `hist_entry.sorted_chain`, callchain helpers (`callchain_total_hits`, `callchain_avg_cycles`, `callchain_cnode_matched`, symbol-name formatting), and evlist/hists sorting.
- Risks/study notes: top-N maintenance is an O(N) replace-min scan, acceptable only because `nr_streams_max` is expected to stay small. Matching logic currently delegates entirely to callchain matching, so any equivalence-policy change belongs there.

## `sources/bpf-next/tools/perf/util/stream.h`
- Purpose: public structures and APIs for hot-stream extraction/matching.
- Important symbols/config: `struct stream`, `struct evsel_streams`, `struct evlist_streams`, plus create/delete, lookup, match, and report entry points.
- Dependencies/integration: callers pass `evlist`/`evsel` and later inspect per-evsel hot streams or produce reports.
- Risks/study notes: ownership is simple but explicit: `evlist_streams__delete()` must clean both the evlist wrapper and per-evsel stream arrays.

## `sources/bpf-next/tools/perf/util/strfilter.c`
- Purpose: parses boolean combinations of glob rules into a filter tree and evaluates/reconstructs them.
- Important symbols/config: operators are `|`, `&`, `!`; parsing is done by `strfilter_node__new()` with recursive handling of parentheses; public APIs are `strfilter__new()`, `strfilter__or()`, `strfilter__and()`, `strfilter__compare()`, and `strfilter__string()`.
- Dependencies/integration: depends on string helpers like `skip_spaces()` and `strglobmatch()`, plus Linux ctype/string/zalloc helpers. It is a reusable predicate layer for string filtering elsewhere in perf.
- Risks/study notes: parser is hand-written and precedence is encoded structurally rather than via a formal grammar, so malformed input paths deserve close reading. Error signaling distinguishes parse errors from OOM by whether the returned error pointer is `NULL`.

## `sources/bpf-next/tools/perf/util/strfilter.h`
- Purpose: public AST/data model and APIs for string filters.
- Important symbols/config: `struct strfilter_node` stores binary/unary tree links and operator/rule pointer; `struct strfilter` owns the root.
- Dependencies/integration: callers construct filters from rule strings, evaluate strings, combine filters, and free them through this interface.
- Risks/study notes: header docs say `strfilter__and` appends “at left of the root”, but implementation actually builds a new root with old filter on the left and new rule on the right.

## `sources/bpf-next/tools/perf/util/string.c`
- Purpose: misc string helpers for parsing sizes, glob/lazy matching, expression string generation, escape/quote-aware tokenization, and character replacement.
- Important symbols/config: exported constants `graph_dotted_line` and `dots`; matching core is `__match_glob()` with support for `*`, `?`, character classes, escaping, optional case folding, and lazy space skipping; other notable APIs are `perf_atoll()`, `strpbrk_esc()`, `strpbrk_esq()`, `strdup_esc()`, `strdup_esq()`, `hex()`, and `strreplace_chars()`.
- Dependencies/integration: used broadly by parsers and filter code (`strfilter.c` depends on `strglobmatch()`); includes Linux kernel/string/ctype helpers and libc allocation/formatting.
- Risks/study notes: `perf_atoll()` is strict about suffix case (`kb` vs `KB`). Escape/quote utilities mutate copied strings in place and have edge-case logic around doubled backslashes and unterminated quotes, so they are worth targeted tests.

## `sources/bpf-next/tools/perf/util/string2.h`
- Purpose: declarations for the generic string helper layer.
- Important symbols/config: exposes matching APIs, integer-expression string builders, escape-aware search/dup helpers, `hex()`, and `strreplace_chars()`. Inline helpers include `strisglob()`, `asprintf_expr_in_ints()`, and `asprintf_expr_not_in_ints()`.
- Dependencies/integration: acts as the shared include surface for filter/parser code across perf.
- Risks/study notes: declares `asprintf__tp_filter_pids()` but that implementation is outside this subset.

## `sources/bpf-next/tools/perf/util/strlist.c`
- Purpose: ordered/set-like string collection built on the generic red-black list helper, with optional file-backed population.
- Important symbols/config: internal node lifecycle hooks (`strlist__node_new/delete/cmp`) back the `rblist`; public behaviors include `strlist__add()`, `strlist__load()`, `strlist__find()`, `strlist__remove()`, `strlist__new()`, and indexed access via `strlist__entry()`.
- Dependencies/integration: depends on `rblist`, stdio/unistd, and `asprintf`; `strlist__parse_list_entry()` supports `file://` URIs and optional `dirname` substitution from `strlist_config`.
- Risks/study notes: `strlist__parse_list()` leaks the duplicated `list` string on early parse error because it returns without freeing `sdup`. Semantics of `file_only` are easy to miss: when `dirname` is set, unresolved entries are either rejected or added literally depending on that flag.

## `sources/bpf-next/tools/perf/util/strlist.h`
- Purpose: public interface for the RB-tree-backed string list.
- Important symbols/config: `struct str_node`, `struct strlist`, `struct strlist_config`, and helpers for emptiness, entry count, presence checks, indexed lookup, and iteration macros.
- Dependencies/integration: intended for perf subsystems that want deduplicated sortable string sets plus optional file expansion.
- Risks/study notes: iteration is over RB-tree order, not insertion order; callers should not assume list semantics despite the name.
