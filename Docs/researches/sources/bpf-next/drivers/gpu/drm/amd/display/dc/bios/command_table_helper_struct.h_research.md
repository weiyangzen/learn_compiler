# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper_struct.h

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper_struct.h`
Defines the central `struct command_table_helper` vtable used by both parser stacks. Important slots cover controller/engine/clock/HPD/PHY/DIG-mode translation, power-gating action mapping, clock-type mapping, and color-depth mapping; many implementations intentionally leave some slots `NULL`. Integration role is critical: command-table code assumes the selected helper table matches the ATOM command revisions the ASIC will use, so mismatched helper selection can become a runtime null-call hazard.
