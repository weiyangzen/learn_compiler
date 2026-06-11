# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_atomfirmware.c

Source group: `group-001320-82d3b3aba3a6`
Grouped report: `Docs/researches/groups/group-001320-82d3b3aba3a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_atomfirmware.c`
- Purpose: parser/helper layer for newer “atom firmware” table formats used on newer ASICs. It replaces parts of legacy ATOMBIOS parsing for firmware capability, VRAM/UMC info, scratch reservations, ECC capabilities, and ASIC init.
- Important symbols/config: `get_index_into_master_table(atom_master_list_of_data_tables_v2_1, ...)` drives table lookup. Helper unions (`firmware_info`, `igp_info`, `umc_info`, `vram_info`, `gfx_info`) select layout by revision. `convert_atom_mem_type_to_vram_type` normalizes firmware memory-type enums into AMDGPU VRAM enums.
- Core flows: `amdgpu_atomfirmware_query_firmware_capability` caches firmware flags; scratch reservation logic in `amdgpu_atomfirmware_allocate_fb_scratch` parses `vram_usagebyfirmware` and may reserve SR-IOV-critical VRAM regions; `amdgpu_atomfirmware_get_*_info` family extracts integrated/UMC/VRAM topology; ECC/capability helpers inspect firmware bits or UMC config; `amdgpu_atomfirmware_asic_init` builds the v2.1 ASIC init command packet from boot clocks.
- Dependencies/integration: used from `amdgpu_atombios_init` when `adev->is_atom_fw` is true; interacts with TTM VRAM reservations, SR-IOV state, `adev->mode_info.firmware_flags`, and firmware blob metadata loaded by the core ATOM parser.
- Risks: revision handling is strict and many unsupported revisions return `-EINVAL`/`-ENODEV`; callers must be resilient. VRAM-width computation varies across APU/dGPU formats and sometimes hardcodes channel width rules like LPDDR5=32-bit. Firmware scratch reservation behavior changes for SR-IOV/dynamic critical region, so virtualization setup depends on these branches being correct.
- Study notes: this file is mostly read-only metadata extraction, unlike `amdgpu_atombios.c` which also executes command tables. Navi+ clock reference selection is notable: `gfx_info` overrides the system reference clock for `spll`.
