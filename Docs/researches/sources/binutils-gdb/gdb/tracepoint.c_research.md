# Research: sources/binutils-gdb/gdb/tracepoint.c

Source group: `group-000395-5fa99238f0d1`
Grouped report: `Docs/researches/groups/group-000395-5fa99238f0d1_research.md`

## `sources/binutils-gdb/gdb/tracepoint.c`
- Purpose: main tracing subsystem for remote targets: tracepoint commands, trace-state variables, action validation/encoding, trace run lifecycle, traceframe navigation, upload/merge of remote trace metadata, and traceframe-info parsing.
- Important symbols: global tracing state includes `tvariables`, `traceframe_number`, `tracepoint_number`, `trace_status`, `default_collect`, and trace-run settings (`disconnected_tracing`, `circular_trace_buffer`, `trace_buffer_size`, `trace_user`, `trace_notes`, `trace_stop_notes`). Core command/lifecycle functions are `start_tracing`, `stop_tracing`, `tfind_1`, `tstatus_command`, `trace_status_mi`, `trace_reset_local_state`, and `query_if_trace_running`.
- Action pipeline: `validate_actionline` checks `collect`, `teval`, and `while-stepping` syntax against each tracepoint location; `encode_actions` / `encode_actions_rsp` lower validated actions into register masks, memory ranges, and agent expressions via `collection_list`; `finalize_tracepoint_aexpr` enforces agent-expression size/stack constraints.
- Tracefile/shared parsing: `parse_trace_status`, `parse_tracepoint_definition`, `parse_tsv_definition`, `encode_source_string`, and merge helpers (`merge_uploaded_tracepoints`, `merge_uploaded_trace_state_variables`) are used both for remote protocol and trace-file ingestion.
- Dependencies: heavily coupled to breakpoint/location internals, expression parser/evaluator, agent-expression generation, remote target tracing hooks, UI/MI output, symbol/block/frame lookup, XML parsing for traceframe info, and convenience/internal variables like `$_sdata`, `$trace_frame`, `$trace_file`.
- Risks/study notes: many heuristics are explicit. `find_matching_tracepoint_location` only loosely matches uploaded tracepoints and ignores action equivalence; `cond_string_is_same` is whitespace-sensitive; `get_traceframe_location` guesses whether a frame is stepping by comparing PC to tracepoint addresses; collection/encoding logic mixes symbol-class special cases with full expression lowering, so edge cases depend on debug info quality and arch register mappings.
