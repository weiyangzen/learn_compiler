# Research: sources/binutils-gdb/gdb/tracefile.c

Source group: `group-000395-5fa99238f0d1`
Grouped report: `Docs/researches/groups/group-000395-5fa99238f0d1_research.md`

## `sources/binutils-gdb/gdb/tracefile.c`
- Purpose: shared trace-file save logic and generic tracefile-target defaults.
- Important symbols: `trace_save` is the core exporter, handling two modes: target-side save via `writer->ops->target_save`, or local reconstruction by downloading trace status/definitions/raw buffer and serializing through writer ops. `tsave_command` parses CLI arguments and `trace_save_tfile` selects the TFILE writer.
- Dependencies: relies on target tracing APIs (`target_get_trace_status`, `target_upload_tracepoints`, `target_get_raw_trace_data`, `target_get_tracepoint_status`), current architecture byte order, and `trace_regblock_size` from tracepoint state.
- Integration role: decouples “save trace data” from concrete file formats through `trace_file_write_ops`; also provides baseline `tracefile_target` behaviors such as `has_memory`, `has_stack`, `thread_alive`, and `get_trace_status`.
- Risks/study notes: the local-save path parses raw target trace buffer block-by-block and assumes only `R/M/V` block types; partial/short reads are fatal; large `M` blocks are streamed chunkwise specifically to avoid buffer/protocol limits; tracefile targets always report no execution capability, which matters when mixed with generic inferior logic.
