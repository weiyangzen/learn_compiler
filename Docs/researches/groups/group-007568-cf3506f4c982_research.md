## `sources/perfetto/test/trace_processor/diff_tests/stdlib/export/tests.py`
- Purpose/integration: golden diff tests for export-facing stdlib SQL, covering `export.to_firefox_profile`, `export.to_svg`, and `slices.with_context`; exercises high-level macros like `export_to_firefox_profile()`, `_svg_timeline!`, `_combine_track_svgs!`, and `_svg_timeline_with_counters!` against real trace fixtures.
- Risks/study notes: inline SVG goldens are extremely brittle to layout, text truncation, style, ordering, or float formatting changes; this file is a good map of the intended modular SVG pipeline from raw slices/thread states/counters to grouped track SVG output.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/dominator_tree_tests.py`
- Purpose/integration: validates `graphs.dominator_tree` via `graph_dominator_tree!` on empty graphs, chains, self-loops, unreachable predecessors, forests, and the classic Lengauer-Tarjan example; uses `unicode`/`char` conversion to make graph structure human-readable.
- Risks/study notes: root handling (`dominator_node_id = NULL`) and exclusion of unreachable nodes are explicit contracts here; parent choice on dense graphs is order-sensitive and intentionally pinned by CSV goldens.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/partition_tests.py`
- Purpose/integration: focused coverage for `graphs.partition`, specifically `tree_structural_partition_by_group!(foo)`, showing how a tree is re-parented when `group_key` boundaries split structural ownership.
- Risks/study notes: only one topology is covered, so this is more of a semantic exemplar than exhaustive validation; the output makes the key contract clear: nodes can become new roots when their group diverges from ancestors.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/scan_tests.py`
- Purpose/integration: tests the lower-level recursive graph primitives `_graph_scan!` and `_graph_aggregating_scan!`; the macro interface is important here because callers pass initial rows, state-key tuples, and the recursive SQL fragment using `$table`.
- Risks/study notes: non-aggregating scan intentionally preserves multiple paths/duplicates, while aggregating scan relies on caller aggregation (`MAX`, `MIN`, etc.); these tests document the difference better than prose would.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/graphs/search_tests.py`
- Purpose/integration: covers graph traversal utilities in `graphs.search`: `graph_reachable_dfs!`, `graph_reachable_bfs!`, `graph_next_sibling!`, and `graph_reachable_weight_bounded_dfs!`, including absent roots, mixed roots, sibling ordering via `sort_key`, and weighted reachability modes.
- Risks/study notes: traversal parent selection is part of the public contract and can change if implementation order changes; the weighted DFS tests are especially useful for understanding the threshold mode argument (`1` vs `0`) without reading the module body.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/create_intervals_tests.py`
- Purpose/integration: validates `intervals.create_intervals` through `_interval_create!(starts, ends)` using synthetic start/end timestamp sets; covers sorted/unsorted input, repeated end reuse, partial matches, empty starts, and equal timestamps.
- Risks/study notes: outputs show important semantics: unmatched starts are dropped, inputs need not be pre-sorted, and ends are not consumed globally; the equal-start/end test implies matching uses a later compatible end, not the same timestamp.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/fill_gaps_tests.py`
- Purpose/integration: exercises `intervals.fill_gaps` via `_intervals_fill_gaps!((group_cols), (value_cols), table)` using synthetic trace bounds from `make_trace_bounds`; verifies gap filling across trace start/end, per-group partitioning, multi-column groups, and NULL-filled filler rows.
- Risks/study notes: this file pins subtle behavior around empty input and “group exists but interval data is NULL” cases; the `union_guarantees_group` case shows the macro treats group identity separately from interval validity.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/intersect_tests.py`
- Purpose/integration: broad coverage for `intervals.intersect`, including `_interval_intersect!`, `_interval_intersect_single!`, and `_interval_intersect_with_col_names!`; also checks equivalence against `SPAN_JOIN` and interoperability with `counters.intervals`.
- Risks/study notes: this is one of the most contract-heavy files in the set: it fixes half-open interval behavior, explicit instant (`dur=0`) handling, unsorted input tolerance, partition semantics, custom column-name support, and large-scale correctness/performance expectations via span-join comparisons.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/tests.py`
- Purpose/integration: mixed coverage for `intervals.overlap` and some intersect helpers: overlap counting, grouped overlap counting, overlap detection, root/child flattening, self-intersection grouping, and overlapping-interval merge routines including partitioned variants.
- Risks/study notes: adjacency and zero-duration handling are explicit here and easy to regress; the merge tests also document that partition keys can be strings, numbers, multiple columns, or NULL-containing tuples.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/linux/cpu.py`
- Purpose/integration: high-level Linux CPU stdlib coverage across `linux.cpu.utilization.system/process/thread/slice`, `linux.cpu.frequency`, `linux.cpu.idle`, `linux.cpu.idle_stats`, and `linux.cpu.idle_time_in_state`; validates per-second tables, interval functions, per-CPU/thread/process cycle accounting, and synthetic idle-state math.
- Risks/study notes: floating-point and duration goldens are sensitive to implementation changes; several tests deliberately preserve `NULL` cycle/frequency outputs when sched runtime exists without frequency coverage, which is an important compatibility point.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/linux/memory.py`
- Purpose/integration: targeted validation for `linux.memory.process` and `linux.memory.high_watermark`, covering intervalized per-process RSS/swap state and RSS high-watermark tracking on a real Android trace.
- Risks/study notes: coverage is narrow but useful for schema expectations; outputs show many memory columns can remain `NULL`, so downstream consumers cannot assume full RSS decomposition is always present.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/linux/tests.py`
- Purpose/integration: integration tests for miscellaneous Linux stdlib modules: perf sample follower counters (`linux.perf.counters`), kernel-thread discovery (`linux.threads`), DSU devfreq (`linux.devfreq`), active block I/O (`linux.block_io`), and IRQ parsing/mapping (`linux.irqs`).
- Risks/study notes: these tests depend heavily on parser and trace-schema details, especially clock conversion and ftrace-derived naming; they are strong end-to-end fixtures but not exhaustive edge-case coverage for the underlying SQL.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/metasql/tests.py`
- Purpose/integration: validates the meta-SQL helper `std.metasql.unparenthesize`, specifically `metasql_unparenthesize_exprlist!`, by using it inside `GROUP BY` clauses with one and multiple expressions.
- Risks/study notes: tiny file, but it pins an important codegen contract for modules that accept parenthesized expression lists and need raw SQL list expansion at call sites.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/pixel/tests.py`
- Purpose/integration: minimal end-to-end test for `pixel.camera`, parsing an atrace-style slice name into `pixel_camera_frames` fields such as `node`, `port_group`, `frame_number`, and `cam_id`.
- Risks/study notes: behavior is regex/string-format driven, so this is brittle to trace text formatting changes; still, it clearly documents the expected canonical form for camera frame labels.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/pkvm/tests.py`
- Purpose/integration: covers `pkvm.hypervisor` by querying the base `pkvm_hypervisor_events` table and then joining back to `slices` with `EXTRACT_ARG` for reason-specific payloads like `host_hcall`, `host_smc`, and `host_mem_abort`.
- Risks/study notes: the exposed `slice_id` is a key integration hook; reason strings, nullable reasons, and arg key names are all contractually frozen by these tests.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/args_functions_tests.py`
- Purpose/integration: validates prelude arg helpers `extract_arg`, `display_value`, and `__intrinsic_arg_set_to_json` using synthetic `track_event.debug_annotations`; covers scalar types, pointers, bools, nested dicts, arrays, missing keys, and order preservation.
- Risks/study notes: JSON key order is intentionally asserted, so reserialization changes can break consumers; pointer formatting (`0xbeef` style) and the distinction between missing vs present-NULL-like values are also pinned here.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/math_functions_tests.py`
- Purpose/integration: simple UDF smoke tests for `LN`, `TRUNC`, `CEIL`, `POW`, `EXP`, and `SQRT`, all executed against empty traces so only SQL function semantics matter.
- Risks/study notes: the main contract is NULL-on-invalid coercion rather than exceptions; this file is more about SQLite/UDF compatibility than Perfetto-specific data flow.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/nested_slices_trace.py`
- Purpose/integration: fixture generator script using `synth_common.create_trace()` to emit a tiny serialized trace with two tracks and nested slices; consumed by slice ancestry tests.
- Risks/study notes: `ms_to_ns` is imported but unused; the important structural detail is that one slice nests within another on the same track while a similarly timed slice on a different track should remain unrelated.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/package_lookup_tests.py`
- Purpose/integration: tests `package_lookup(uid)` against a synthetic `packages_list` packet, covering system UID naming, shared UID preference rules, multi-user UID normalization, unknown UID fallback, and NULL handling.
- Risks/study notes: preferred-package selection is part of the contract here (`gms` over `gsf`, app package over provider); this is policy-heavy logic, not just lookup presence.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/pprof_functions_tests.py`
- Purpose/integration: validates stack/profile binary helpers `CAT_STACKS`, `STACK_FROM_STACK_PROFILE_CALLSITE`, `STACK_FROM_STACK_PROFILE_FRAME`, and `EXPERIMENTAL_PROFILE`; outputs are asserted as serialized proto payloads via `BinaryProto` and `PrintProfileProto`.
- Risks/study notes: these are ABI-like tests for binary encoding and stack ordering, not just SQL text output; sample aggregation, default sample types, and annotated frame labeling are all visible compatibility points.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/regexp_extract.py`
- Purpose/integration: exercises `REGEXP_EXTRACT` on matching, repeated calls, no-match, and optional-group cases with no trace dependency.
- Risks/study notes: the most interesting contract is optional-group behavior: when the optional capture is absent, the function returns the full match (`"ac"`), not `NULL`, which is easy to miss.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/regexp_replace_simple.py`
- Purpose/integration: smoke tests for `REGEXP_REPLACE_SIMPLE`, covering basic replacement, no-op replacement, and the empty-pattern interpolation case.
- Risks/study notes: the empty-pattern result (`|a|b|c|d|e|`) is the notable semantic edge; this file is tiny but fixes that behavior explicitly.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/slices_tests.py`
- Purpose/integration: validates `slice_is_ancestor` against the generated `nested_slices_trace.py` fixture by self-joining `slice` and checking ancestor relations across names.
- Risks/study notes: this test distinguishes structural ancestry from mere timestamp containment; cross-track overlap must not produce ancestry.

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/unhex.py`
- Purpose/integration: tests the `unhex` helper across prefixed/unprefixed input, whitespace, case normalization, zero, NULL, and a larger numeric value.
- Risks/study notes: behavior is integer-oriented rather than blob-oriented, and permissive trimming/case handling are part of the public contract pinned here.
