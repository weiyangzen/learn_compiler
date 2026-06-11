# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_awg_utils.h

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_awg_utils.h`
Purpose: public interface for the AWG helper. It declares `AWG_MAX_INST`, the generation parameter/timing structs, and `sti_awg_generate_code_data_enable_mode()`; integration role is a narrow helper ABI for callers that own the output RAM and timing description. Study note: the explicit split between active, blanking, and trailing pixels/lines maps directly to how replay/skip instructions are emitted.
