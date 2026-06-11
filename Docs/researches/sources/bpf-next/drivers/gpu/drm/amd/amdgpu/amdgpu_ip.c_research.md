# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ip.c

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ip.c`
Central IP-block registry/helpers for `amdgpu_device`: builds logical-to-physical instance maps, adds `amdgpu_ip_block_version` entries, and exposes generic suspend/resume, gating, idle, and validity queries. `amdgpu_ip_map_init()` currently maps only `GC_HWIP`, `SDMA0_HWIP`, and `VCN_HWIP`; `JPEG` is treated as a `VCN` alias.

It depends on `adev->ip_blocks[]`, per-block `amd_ip_funcs`, harvest masks, and `adev->ip_map`. Integration role is cross-driver dispatch: later code asks “is block X present/valid/hw-on?” through this layer. Risks/study notes: instance remapping is intentionally partial, so new HWIPs need explicit map support if logical/physical numbering diverges; `set_*gating_state()` returns the last error only; `amdgpu_device_ip_block_add()` skips harvested VCN/JPEG silently.
