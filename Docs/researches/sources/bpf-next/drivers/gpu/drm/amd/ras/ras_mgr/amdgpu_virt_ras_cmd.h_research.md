# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_virt_ras_cmd.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_virt_ras_cmd.h`
Purpose: header defining VF RAS transport state and helper APIs.

Important symbols/configuration:
- `remote_batch_trace_mgr`, `amdgpu_virt_shared_mem`, `vram_blocks_ecc`, `amdgpu_virt_ras_cmd` describe cached remote state and synchronization.
- Declares VF lifecycle, command handling, remote-uniras enablement, and address-conversion helpers.

Dependencies:
- Includes `ras.h` and relies on rascore command/log structs.

Integration role:
- Private manager-side VF support interface.

Risks:
- Exposes mutable transport state directly.

Study notes:
- `remote_access_lock` serializes use of shared command memory.
