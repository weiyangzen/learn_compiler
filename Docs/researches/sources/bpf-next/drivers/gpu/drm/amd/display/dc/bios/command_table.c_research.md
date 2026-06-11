# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table.c`
Legacy ATOMBIOS command dispatcher for DAL/DC BIOS operations. `dal_bios_parser_init_cmd_tbl()` probes command-table revisions via `amdgpu_atom_parse_cmd_header()` and installs version-specific handlers into `bp->cmd_tbl`; the visible implementations cover DIG encoder/transmitter control, pixel clock programming, spread spectrum, PLL adjustment, CRTC source/timing/enable, DAC control, external encoder control, display power gating, and DCE clock programming. Core dependencies are `amdgpu_atom_execute_table()`, ATOM parameter structs/macros from `atom.h`, and conversion callbacks in `bp->cmd_helper`; integration-wise this is the translation layer from DAL abstractions (`bp_*` structs/enums) to firmware ABI payloads. Main risks are heavy revision coupling, pervasive unit/endian conversions (`KHz` vs `10KHz`, `100Hz`, `cpu_to_le*`), frequent null/unsupported handler installs, and several fragile code paths that assume valid enums or use `BREAK_TO_DEBUGGER()` instead of graceful failure.
