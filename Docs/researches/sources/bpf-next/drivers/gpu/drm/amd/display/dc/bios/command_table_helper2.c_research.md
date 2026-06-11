# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper2.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper2.c`
Newer helper-table selector for command-table v2 / DCN-era firmware paths. It extends DCE-version coverage up through multiple `DCN_VERSION_*` values and reimplements only the smaller conversion subset needed by the newer command tables (`controller_id`, transmitter, encoder mode/id, ref-clk-source). Risk-wise, unsupported/unknown versions still return the DCE112 table while reporting `false`, so callers must interpret both the helper pointer and the boolean.
