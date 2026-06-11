# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/bt.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/bt.py`
- Purpose: serves DAP `stackTrace`, formatting frame names, parameters, line/module decorations, and instruction-pointer references.
- Important symbols/config: `_compute_parameters` builds parameter text controlled by `StackFrameFormat`; `_backtrace` uses `dap_frame_generator` and `apply_format`; `check_stack_frame` normalizes optional format keys.
- Dependencies/integration/risks: depends on `.frames`, `.modules`, `.scopes.symbol_value`, `.state.set_thread`, `.sources.make_source`; omits `totalFrames` intentionally for incremental loading, and frame name rendering mixes user-facing text with protocol fields, so formatting choices here directly affect client UI behavior.
