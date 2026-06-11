# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_cmd.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_cmd.h`
Purpose: header for AMDGPU-specific command IDs and memory-FD translation request/response structures.

Important symbols/configuration:
- Defines AMDGPU-private ID range with `RAS_CMD__TRANSLATE_MEMORY_FD`.
- Declares `ras_cmd_translate_memory_fd_req/rsp`.
- Declares `amdgpu_ras_handle_cmd()` and `amdgpu_ras_submit_cmd()`.

Dependencies:
- Includes `ras.h`, so it builds on the common rascore command/type system.

Integration role:
- Small extension point for manager-local commands beyond the common RAS interface.

Risks:
- The translate-memory-FD structures are declared here but not implemented in the visible C files, so consumers must not assume support from this subset alone.

Study notes:
- This header is sparse; most manager command behavior lives in `amdgpu_ras_cmd.c`.
