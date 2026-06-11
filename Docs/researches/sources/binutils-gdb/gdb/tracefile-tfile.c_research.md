# Research: sources/binutils-gdb/gdb/tracefile-tfile.c

Source group: `group-000395-5fa99238f0d1`
Grouped report: `Docs/researches/groups/group-000395-5fa99238f0d1_research.md`

## `sources/binutils-gdb/gdb/tracefile-tfile.c`
- Purpose: implements the `tfile` trace-file target and the writer/reader for GDB’s local `TFILE` trace dump format.
- Important symbols: `tfile_target` overrides `close`, `fetch_registers`, `xfer_partial`, `trace_find`, `get_trace_state_variable_value`, and `traceframe_info`. Writer ops include `tfile_write_header`, `tfile_write_status`, `tfile_write_uploaded_tp`, `tfile_write_tdesc`, `tfile_write_raw_data`, and `tfile_end`. Global file-state includes `trace_fd`, `trace_frames_offset`, `cur_offset`, `cur_data_size`, `trace_regblock_size`, and `trace_tdesc`.
- Format/dependencies: header magic is `"\x7fTRACE0\n"`, definitions are newline-delimited textual records (`R`, `status`, `tp`, `tsv`, `tdesc`), followed by binary traceframe data terminated by a zero tracepoint number. Parsing delegates shared syntax to `parse_trace_status`, `parse_tracepoint_definition`, and `parse_tsv_definition`.
- Integration role: lets GDB reopen saved trace runs as a target, synthesize an inferior/thread, expose memory/registers/trace variables from the selected traceframe, and merge uploaded tracepoints/TSVs back into the live debugger state.
- Risks/study notes: file parsing is manual and assumes fixed field widths/endianness per current architecture; `traceframe_walk_blocks` only knows `R/M/V` blocks and errors on unknown types; address recovery for `tfind pc/range/outside` falls back to tracepoint address, explicitly heuristic; lots of mutable file-global state means only one active tfile context is supported.
