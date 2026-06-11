# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_atombios.c

Source group: `group-001320-82d3b3aba3a6`
Grouped report: `Docs/researches/groups/group-001320-82d3b3aba3a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_atombios.c`
- Purpose: classic ATOMBIOS parser/adapter for display, clocks, voltages, MC timing tables, scratch registers, and sysfs exposure. It bridges raw VBIOS tables/commands into `amdgpu_device` state and helper objects.
- Important symbols/config: table parsing is driven by `GetIndexIntoMasterTable(...)` plus `amdgpu_atom_parse_data_header`/`amdgpu_atom_parse_cmd_header`. `object_connector_convert[]` maps ATOM connector object IDs to DRM connector enums. Scratch register helpers manipulate BIOS-owned state bits like `ATOM_S6_CRITICAL_STATE` and `ATOM_S2_CURRENT_BL_LEVEL_MASK`.
- Core areas: I2C/GPIO discovery (`amdgpu_atombios_lookup_i2c_gpio`, `amdgpu_atombios_lookup_gpio`, `amdgpu_atombios_i2c_init`), connector/encoder/router topology enumeration (`amdgpu_atombios_get_connector_info_from_object_table`), firmware/PLL metadata extraction (`amdgpu_atombios_get_clock_info`, `amdgpu_atombios_get_clock_dividers`), spread-spectrum lookup, voltage table parsing, and scratch/sysfs init/fini.
- Dependencies/integration: depends on ATOM table layout types from `atom.h`/`atombios.h`, display registration hooks (`amdgpu_display_add_encoder`, `amdgpu_display_add_connector`, `amdgpu_link_encoder_connector`), I2C layer (`amdgpu_i2c_create`), register access macros (`RREG32`, `WREG32`), and `amdgpu_atom_execute_table` for command tables.
- Risks: almost every parser branches on firmware revision/contents; unsupported `frev/crev` pairs usually fail hard or silently skip functionality. The file assumes BIOS-provided record sizes and offsets are sane after header validation; malformed tables can still cause fragile parsing paths. Some register accessor stubs (`cail_pll_*`, `cail_mc_*`) return/do nothing, so interpreter features using those spaces appear intentionally unsupported here.
- Study notes: the driver supports both legacy ATOMBIOS and newer “atom firmware” flows; `amdgpu_atombios_init` selects scratch allocator/init path based on `adev->is_atom_fw`. Clock parsing here is pre-atomfirmware style and populates richer PLL bounds than the newer path.
