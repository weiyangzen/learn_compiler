# Research: sources/babeltrace/src/plugins/ctf/fs-src/query.cpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-src/query.cpp`
- Purpose: implements source-component queries for metadata text, trace stream info, and support detection.
- Important symbols: `metadata_info_query()`, `trace_infos_query()`, `support_info_query()`, plus helpers `add_range()`, `convertCyclesToNs()`, `populate_stream_info()`, `populate_trace_info()`.
- Dependencies/config: reuses `read_src_fs_parameters()` and `ctf_fs_component_create_ctf_fs_trace()` from `fs.cpp`; decodes metadata through `MetadataStreamDecoder`; validates query params with static descriptor tables.
- Integration role: exposes lightweight introspection without instantiating a running source component. `trace_infos_query()` still builds the same trace/index model, so query output reflects the same grouping/indexing logic as runtime execution.
- Risks: support detection returns heuristic weights (`0.0`, `0.75`) instead of a definitive boolean; `populate_stream_info()` assumes non-empty index entries and only sets ranges when both packet bounds exist.
- Study notes: `metadata_info_query()` normalizes CTF 1.8 plaintext output by prepending the `/* CTF 1.8 */` signature if the decoded metadata text lacks it.
