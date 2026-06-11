# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mgr.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mgr.h`
Purpose: public manager header defining manager state and AMDGPU-visible RAS manager APIs.

Important symbols/configuration:
- `enum ras_ih_type` distinguishes controller/consumer/fatal interrupt origins.
- `struct ras_ih_info` carries either an IV entry or poison-consumption callback data.
- `struct amdgpu_ras_mgr` stores `ras_core`, delayed work, event manager, VF command state, readiness flags, pause/completion state.
- Declares lifecycle, interrupt, command, reset, and query helpers.

Dependencies:
- Includes `ras.h` and `amdgpu_ras_process.h`.

Integration role:
- Main header other AMDGPU subsystems would include to interact with unified RAS manager services.

Risks:
- Header exposes internal state structure directly, so layout changes have wide compile impact.

Study notes:
- The manager caches `last_poison_consumption_seqno` to de-duplicate sequence handling.
