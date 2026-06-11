# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper2.h

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper2.h`
Declarations for the newer helper selection API and conversion helpers, wired to `command_table_helper2_dce112.h` rather than the legacy DCE112 header. It exists to keep the newer parser stack separate from the older helper namespace. Study note: like the `.c` file, this is a parallel API surface, not a superset of the legacy header.
