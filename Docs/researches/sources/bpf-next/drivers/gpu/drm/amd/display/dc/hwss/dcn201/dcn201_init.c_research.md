# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_init.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_init.c`
- Purpose: assembles the DCN2.01 vtable by combining DCN2.01 overrides with inherited DCE110/DCN1.0/DCN2.0 behavior.
- Important symbols: `dcn201_funcs` switches `init_hw`, `update_plane_addr`, `unblank_stream`, `pipe_control_lock`, `set_dmdata_attributes`, and `set_cursor_attribute` to DCN2.01 implementations. `dcn201_private_funcs` replaces pipe programming/MPCC/init blank paths and leaves some newer features `NULL`.
- Dependencies/integration: depends on `dcn201_hwseq.h` plus earlier generation hwseq headers. `dcn201_hw_sequencer_construct()` is the install point.
- Risks/study notes: this generation disables or omits several hooks relative to DCN2.0 (`power_down_on_boot`, stream gating, DSC power gating, ODM update), which is a useful clue when comparing feature support across ASICs.
