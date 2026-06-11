# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce60/command_table_helper_dce60.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce60/command_table_helper_dce60.c`
DCE6/SI helper-table implementation for legacy command tables. Unlike newer helpers it fully populates older conversion callbacks such as `assign_control_parameter`, `transmitter_bp_to_atom`, `clock_source_id_to_ref_clk_src`, and nonzero DIG FE selection, matching the older ATOM command payloads used by SI-era BIOS tables. Risks are the many default/fallback mappings on invalid enums and the strong assumption that older ASICs still use V5 transmitter encodings consistently.
