# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_atomfirmware.h

Source group: `group-001320-82d3b3aba3a6`
Grouped report: `Docs/researches/groups/group-001320-82d3b3aba3a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_atomfirmware.h`
- Purpose: header for atom-firmware-specific helpers.
- Important symbols: `get_index_into_master_table(...)` macro computes 16-bit table indices by field offset in the generated master table struct; declarations cover capability queries, VRAM/UMC/UMA info, ECC support, firmware scratch allocation, reserved FB sizing, and ASIC init.
- Dependencies/integration: consumers are AMDGPU bring-up and mode-setting code that need firmware-derived capabilities without depending on legacy ATOMBIOS parser details.
- Risks/study notes: the API surface is intentionally narrower than `amdgpu_atombios.h`; it exposes high-level queries rather than raw table-walking helpers, reflecting the newer firmware path’s role as metadata provider.
