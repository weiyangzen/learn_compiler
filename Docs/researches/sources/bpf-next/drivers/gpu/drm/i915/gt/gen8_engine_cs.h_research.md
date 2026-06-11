# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/gen8_engine_cs.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen8_engine_cs.h`
- Purpose: declares the engine-CS emission entry points and provides inline packet builders for PIPE_CONTROL, GGTT writes, and `MI_FLUSH_DW`.
- Important symbols: `__gen8_emit_pipe_control()`, `gen8_emit_pipe_control()`, `gen12_emit_pipe_control()`, `gen8/gen12_emit_ggtt_write_rcs()`, `gen8_emit_ggtt_write()`, `__gen8_emit_flush_dw()`.
- Dependencies: command bit definitions from `intel_gpu_commands.h`, register constants from `intel_gt_regs.h`, and alignment/assertion helpers like `GEM_BUG_ON()` and `IS_ALIGNED()`.
- Integration role: central ABI-like helper surface for all command emission in `gen8_engine_cs.c`; any caller relies on these helpers to lay out exact six-DW PIPE_CONTROL and four-DW flush packets.
- Risks: alignment requirements are strict (`gtt_offset` qword alignment, MI_FLUSH_DW bit-5 restriction); helper semantics differ slightly between gen8/gen12 via split flag groups.
- Study notes: this header is the shortest path to understanding the raw packet encodings used by the request emission code.
