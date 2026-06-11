# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/hw_sequencer.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/hw_sequencer.h`
- Public HW sequencing contract for AMD DC: declares the block-step parameter structs, `union block_sequence_params`, `enum block_sequence_func`, `struct hw_sequencer_funcs`, and helper/build/execution APIs such as `hwss_execute_sequence()` and many `hwss_add_*()` builders.
- Important configuration surfaces are the enum ordering and `MAX_HWSS_BLOCK_SEQUENCE_SIZE` (`HWSS_BLOCK_SEQUENCE_FUNC_COUNT * MAX_PIPES`), plus the large function-pointer vtable that owns end-to-end pipe/stream/clock/writeback/power sequencing. The header also exposes many “fast sequence” wrappers that take `union block_sequence_params *`, implying a generic dispatcher pattern.
- Integration/risk notes: depends heavily on `dc_types.h`, `core_status.h`, `clock_source.h`, `timing_generator.h`, `opp.h`, `link_encoder.h`, `hw_shared.h`, `dsc.h`, and core objects like `pipe_ctx`/`dc_state`. Risks are enum/union drift, step-count overruns if builders are misused, and ABI-style sensitivity where adding a new enum must stay above `HWSS_BLOCK_SEQUENCE_FUNC_COUNT` and be mirrored in dispatcher/build logic.
