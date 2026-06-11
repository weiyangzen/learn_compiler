# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_virt_ras_cmd.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_virt_ras_cmd.c`
Purpose: SR-IOV/VF-side transport and local caching for unified RAS commands executed remotely.

Important symbols/configuration:
- `amdgpu_virt_ras_get_cmd_shared_mem()` locates shared telemetry/cmd buffers inside reserved VRAM regions and computes guest physical addresses.
- `amdgpu_virt_ras_remote_ioctl_cmd()` serializes a `ras_cmd_ctx` into shared memory, sends a remote command, and copies results back under `remote_access_lock`.
- Local VF handlers add convenience behaviors for CPER snapshot/records and block ECC status, with batch caching in `batch_mgr`.
- Auto-update support for `GET_ALL_BLOCK_ECC_STATUS` is configured via `RAS_CMD__SET_CMD_AUTO_UPDATE`.
- `amdgpu_virt_ras_sw_init/hw_init/...` manage per-VF transport state.

Dependencies:
- Uses SR-IOV telemetry layout types, reserved VRAM bookkeeping, remote-send hooks, user-copy helpers, and manager command reentry.

Integration role:
- Makes unified RAS features usable in VFs by tunneling commands to PF/firmware-managed shared memory.

Risks:
- Shared-memory address derivation depends on two possible reserved VRAM bases and pointer ordering assumptions.
- `copy_to_user()` is done after remote fetch/build; failure collapses to generic error.
- Auto-update state is local and reset-sensitive.

Study notes:
- This file mixes transport, caching, and some user-facing formatting logic; it is more than a thin RPC stub.
