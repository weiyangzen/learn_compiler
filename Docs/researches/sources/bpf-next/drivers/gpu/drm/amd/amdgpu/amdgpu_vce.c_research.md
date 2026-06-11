# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vce.c

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vce.c`
- Purpose: legacy VCE encode block support: firmware discovery, BO allocation, session-handle tracking, suspend/resume, power gating, IB/ring testing, and command-stream validation/relocation.
- Important symbols: `amdgpu_vce_firmware_name` centralizes ASIC-to-firmware mapping; `amdgpu_vce_early_init/sw_init/sw_fini` load firmware and allocate the VCPU BO; `amdgpu_vce_ring_parse_cs` validates session/task/BO commands and patches relocations in non-VM mode; `amdgpu_vce_ring_parse_cs_vm` does the lighter VM-mode handle lifecycle validation.
- Dependency surface: firmware loader, BO create/free/validate helpers, ring/job/IB helpers, `drm_sched_entity`, and address/mapping lookup via `amdgpu_cs_find_mapping`.
- Integration role: equivalent to UVD but for encoding: it enforces VCE firmware protocol structure, constrains BOs to avoid 4GB boundary crossings, tracks per-file sessions, and exposes standardized ring test and fence emission hooks.
- Risks: parsing is again security-critical because command lengths, command IDs, and relocations are userspace-influenced; the two-pass parse in `amdgpu_vce_ring_parse_cs` mutates session state during validation and then conditionally rolls it back; suspend rejects active sessions outright.
- Study notes: key differences from UVD are the explicit 4GB-boundary validation and the split between full relocation validation and VM-mode session-only validation.
