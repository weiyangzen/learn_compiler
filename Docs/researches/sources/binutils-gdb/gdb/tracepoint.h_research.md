# Research: sources/binutils-gdb/gdb/tracepoint.h

Source group: `group-000395-5fa99238f0d1`
Grouped report: `Docs/researches/groups/group-000395-5fa99238f0d1_research.md`

## `sources/binutils-gdb/gdb/tracepoint.h`
- Purpose: public data model and API surface for tracing, tracepoints, traceframes, uploaded trace metadata, and collection encoding.
- Important symbols: `traceframe_info`, `trace_state_variable`, `trace_status`, `uploaded_tp`, `uploaded_tsv`, `static_tracepoint_marker`, `memrange`, and `collection_list`. Operational APIs cover traceframe selection (`get_traceframe_number`, `set_current_traceframe`, `tfind_1`), trace run control (`start_tracing`, `stop_tracing`, `trace_status_mi`), parsing/merging (`parse_trace_status`, `parse_tracepoint_definition`, `merge_uploaded_tracepoints`, `merge_uploaded_trace_state_variables`), and save support (`trace_save_tfile`).
- Dependencies: depends on breakpoint abstractions, memrange utilities, agent expressions, target data types, and GDB architecture/value layers via transitive users.
- Integration role: central contract shared by remote tracing, tracefile save/load, CLI commands, MI reporting, and any module that needs traceframe memory/register/variable context.
- Risks/study notes: several structs expose raw pointers and linked-list ownership (`uploaded_tp`, `uploaded_tsv`, `trace_status` string fields), so lifetime management stays manual. `collection_list` mixes protocol serialization concerns with semantic collection bookkeeping, which is efficient but couples UI-visible “wholly collected/computed” notes to transport encoding.
