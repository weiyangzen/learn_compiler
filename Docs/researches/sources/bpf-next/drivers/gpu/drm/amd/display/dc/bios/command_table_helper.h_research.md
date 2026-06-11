# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper.h

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper.h`
Public declarations for the legacy helper layer plus includes for DCE-specific helper providers and the shared helper-struct definition. Its main integration role is to let parser construction pick a helper vtable by `enum dce_version`. The main study note is that many conversions are indirect through `struct command_table_helper`, not called directly.
