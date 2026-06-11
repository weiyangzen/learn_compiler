# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dchubbub.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/dchubbub.h`
- Public abstraction for the shared DCHUBBUB block, which manages memory interface arbitration, VM, watermarks, DET/compbuf partitioning, self-refresh, and performance monitoring.
- Important structures are watermark/page-table/address config types, `struct dcn_hubbub_state`, `struct dcn_hubbub_reg_state`, latency/perf structs, and the broad `hubbub_funcs` vtable including watermark programming, self-refresh control, DET/compbuf sizing, arbiter programming, VM init, perf counters, and QoS profile forcing.
- Integration/risk notes: single shared block in `resource_pool.hubbub`; used by bandwidth programming and HW sequencing. Risks are global side effects, safe-to-lower sequencing requirements, and tension between per-pipe DET allocation and shared compbuf/arbiter state.
