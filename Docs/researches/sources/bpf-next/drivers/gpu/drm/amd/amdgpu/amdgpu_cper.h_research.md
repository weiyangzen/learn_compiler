# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cper.h

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cper.h`
Purpose: type definitions, size/offset macros, and exported APIs for AMDGPU CPER support.

Important symbols/configuration:
- Size macros: `HDR_LEN`, `SEC_DESC_LEN`, `BOOT_SEC_LEN`, `FATAL_SEC_LEN`, `NONSTD_SEC_LEN`.
- Offset macros: `SEC_DESC_OFFSET`, `BOOT_SEC_OFFSET`, `FATAL_SEC_OFFSET`, `NONSTD_SEC_OFFSET`.
- `enum amdgpu_cper_type` distinguishes runtime, fatal, boot, and bad-page-threshold records.
- `struct amdgpu_cper` stores enable state, unique ID, accounting, a pointer ring placeholder array, `ring_buf`, and locks.

Dependencies:
- Includes `amd_cper.h` and `amdgpu_aca.h`.

Integration role:
- Defines the record layout contract shared by CPER creation code and any reader/owner of `adev->cper`.

Risks:
- `struct amdgpu_cper` contains both `wptr` and `ring_buf`; callers must be clear which write pointer is authoritative.
- Offset macros encode layout assumptions that must track struct definitions exactly.

Study notes:
- This header is the map for the pointer arithmetic in `amdgpu_cper.c`.
