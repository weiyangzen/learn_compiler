# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table2.h

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table2.h`
Declares the newer firmware-parser `struct cmd_tbl`, extending the legacy surface with `get_smu_clock_info` and `enable_lvtma_control`. It is the interface paired with `command_table2.c`, and its slots reflect the reduced/newer command set actually wired for DCN-era firmware. Study note: it reuses the same `struct cmd_tbl` tag name as the legacy header, so correctness depends on build/include separation rather than type names.
