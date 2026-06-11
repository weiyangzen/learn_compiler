# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fw_attestation.c

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fw_attestation.c`
- Purpose: exposes firmware attestation records from VRAM through a debugfs file.
- Important symbols/config: `FW_ATTESTATION_DB_COOKIE`, `FW_ATTESTATION_RECORD_VALID`, and `FW_ATTESTATION_MAX_SIZE` validate the attestation database layout. Local record/header structs model the VRAM format.
- Core logic: `amdgpu_fw_attestation_debugfs_read()` gets the PSP-provided record address, reads the DB header from VRAM on first read, checks cookie/version bounds, then reads one `FW_ATT_RECORD` per read position and copies it to userspace until it hits an invalid record.
- Support gating: `amdgpu_is_fw_attestation_supported()` excludes APUs and specific MP0 IP versions, and otherwise enables support for `asic_type >= CHIP_SIENNA_CICHLID`.
- Dependencies: PSP hook `psp_get_fw_attestation_records_addr()`, raw VRAM access via `amdgpu_device_vram_access()`, debugfs, and DRM logging.
- Risks/study notes: the ABI exposed here is the raw internal record struct, not a formatted text interface. Bounds are capped to 4 KiB total, but correctness still depends on PSP-provided VRAM addresses and record validity markers.
