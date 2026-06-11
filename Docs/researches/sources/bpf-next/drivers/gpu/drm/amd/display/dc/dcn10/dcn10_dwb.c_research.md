# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_dwb.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_dwb.c`
Minimal DCN1 display-writeback controller implementation: `dwb1_get_caps()` advertises a 2-pipe DWB with scaler support, `dwb1_enable()` power-ungates and enables WB, `dwb1_disable()` stops capture, resets the block, and re-enables gating. Integration is through the `dwbc_funcs` vtable and `dcn10_dwbc_construct()`, with all register access abstracted by `dwbc_regs/dwbc_shift/dwbc_mask`. Risks/study notes: functionality is deliberately sparse (`update`, stereo, scaler programming hooks are `NULL`), so higher layers must not assume richer DWB features on DCN1.
