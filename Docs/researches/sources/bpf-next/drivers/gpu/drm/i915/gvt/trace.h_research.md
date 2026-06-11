# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/trace.h

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/trace.h`
- Purpose: defines GVT tracepoints for page-table shadowing, GMA translation, command parsing, interrupt propagation, MMIO switching, and MSI injection.
- Important symbols: `TRACE_EVENT()` blocks for `spt_alloc`, `spt_free`, `gma_translate`, `gvt_command`, `write_ir`, `render_mmio`, etc.; `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` for trace generation.
- Dependencies/integration: kernel tracepoint framework, string formatting, and GVT runtime callsites elsewhere in the subsystem.
- Risks: several events stringify into fixed-size buffers (`MAX_BUF_LEN`, `GVT_CMD_STR_LEN`, `GVT_TEMP_STR_LEN`), so output truncation is possible. Trace payloads include raw command arrays, which can be verbose/costly.
- Study notes: useful for understanding what subsystem authors considered observable/debug-worthy.
