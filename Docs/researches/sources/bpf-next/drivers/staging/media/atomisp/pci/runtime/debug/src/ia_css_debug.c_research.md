# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/debug/src/ia_css_debug.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/debug/src/ia_css_debug.c`
- Large host-side debug/inspection module for AtomISP runtime state: dtrace level control, FIFO dumps, binary/frame printers, SP debug-state decoders, ISP parameter dumps, pipeline graphviz emission, trace-buffer dumping, and config-structure logging.
- Important symbols: `ia_css_debug_dtrace`, `ia_css_debug_frame_print`, `ia_css_debug_dump_isp_params`, `ia_css_debug_pipe_graph_dump_*`, `findf_dmem_params`, `debug_dump_one_trace`, and the global/static helpers `pg_inst`, `dot_id_input_bin`, `ring_buffer`, `queue_id_to_str`, `pipe_id_to_str`. It depends on many firmware/runtime contracts: SP DMEM symbols (`sp_address_of(...)`), FIFO monitor APIs, binary memory offsets, per-kernel `*_dump()` hooks, and hardware trace macros.
- Integration/risk notes: this file is a cross-cutting observability hub wired into pipeline, stream, queue, ISP-param, and input-system subsystems. It assumes many pointers/offset tables exist and often uses global mutable buffers/state, so debug output is not thread-safe; several paths are brittle to firmware/layout drift, and some debug strings/paths look ad hoc (`"squepfstqkt"`, staged string splitting logic, static “last seen” indices).
