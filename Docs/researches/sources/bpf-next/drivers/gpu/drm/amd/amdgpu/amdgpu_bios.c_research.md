# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_bios.c

Source group: `group-001320-82d3b3aba3a6`
Grouped report: `Docs/researches/groups/group-001320-82d3b3aba3a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_bios.c`
- Purpose: VBIOS acquisition and validation layer. It tries multiple platform/device-specific sources, verifies ATOM signature/layout, and marks whether the image should use atom firmware parsing.
- Important symbols/config: signature helpers `AMD_IS_VALID_VBIOS`, `AMD_VBIOS_SIGNATURE`, `AMD_VBIOS_LENGTH`; `check_atom_bios` validates 0x55/0xAA ROM header and `"ATOM"`/`"MOTA"` marker at the BIOS header pointer.
- Core flows: BIOS can come from VRAM (`amdgpu_read_bios_from_vram`), PCI ROM BAR (`amdgpu_read_bios`), ASIC ROM reader (`amdgpu_read_bios_from_rom` / `amdgpu_soc15_read_bios_from_rom`), platform ROM, ACPI ATRM, ACPI VFCT, or disabled ROM helper. `amdgpu_get_bios_apu` and `_dgpu` choose different fallback orders; `amdgpu_get_bios` also sets `adev->is_atom_fw = adev->asic_type >= CHIP_VEGA10` on success.
- Dependencies/integration: touches PCI/ACPI/IO memory, SR-IOV dynamic critical region helpers, ASIC callbacks (`read_bios_from_rom`, `read_disabled_bios`), and ATOM parsing via `check_atom_bios`.
- Risks: source precedence is platform-sensitive and divergent between APU and dGPU paths. VRAM copy path uses a fixed 256 KiB size unless dynamic SR-IOV metadata overrides it. BIOS validation is format-level only; a syntactically valid but semantically wrong image could still pass.
- Study notes: APU fallback includes platform BIOS because integrated images may live in system firmware; dGPU path prefers ATRM/VFCT and may prefer ROM shadow resource ordering via `amdgpu_prefer_rom_resource`.
