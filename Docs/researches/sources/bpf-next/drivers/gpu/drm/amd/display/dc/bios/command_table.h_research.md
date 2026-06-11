# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table.h

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table.h`
Declares the legacy `struct cmd_tbl` vtable used by `bios_parser` to issue BIOS commands after runtime revision selection. Important symbols are the function-pointer slots for encoder, transmitter, clock, timing, DAC, power-gating, and DCE-clock operations plus `dal_bios_parser_init_cmd_tbl()`. Its role is pure interface glue between parser code and ASIC/version-specific implementations; the main study point is that unsupported commands are represented by `NULL` slots, so callers must tolerate sparse capability.
