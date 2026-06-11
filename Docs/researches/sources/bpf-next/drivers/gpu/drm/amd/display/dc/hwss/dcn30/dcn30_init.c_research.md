# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_init.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_init.c`
- Purpose: installs the DCN3.0 hardware sequencer function tables.
- Important symbols: public table adopts new DCN3.0 behaviors such as `update_info_frame`, `disable_pixel_data`, writeback ops, `program_dmdata_engine`, MALL idle optimizations, hardware release, and underflow debug hooks. Private table adds DCN3.0 input/output transfer programming and writeback-tree programming.
- Dependencies/integration: composes `dcn30_hwseq` with earlier DCE/DCN helpers and DCN2.1 ABM functions.
- Risks/study notes: this is the inheritance boundary where DCN3.0 begins to substitute color and power-management logic instead of only overriding a few isolated hooks.
