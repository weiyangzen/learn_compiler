# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_debugfs.h

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_debugfs.h`
Purpose: declarations for AMDGPU debugfs init hooks.

Important symbols/configuration:
- Declares module-level init helpers for regs, firmware, GEM, fence, MES event log, per-file VM debug, and per-queue userq debug.

Dependencies:
- Forward-declares `struct amdgpu_usermode_queue`.

Integration role:
- Thin interface used by other AMDGPU compilation units.

Risks:
- `amdgpu_debugfs_fini()` is declared here but not implemented in the provided subset.

Study notes:
- Only an API index; behavior lives in `amdgpu_debugfs.c` and other debugfs-related units.
