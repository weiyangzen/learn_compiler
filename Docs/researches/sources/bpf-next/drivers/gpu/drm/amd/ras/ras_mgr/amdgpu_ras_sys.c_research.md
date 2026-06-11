# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_sys.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_sys.c`
Purpose: AMDGPU implementation of rascore’s system callback table.

Important symbols/configuration:
- `amdgpu_ras_sys_event_notifier()` handles rascore events such as bad-page detection, poison consumption, RMA, fatal error, HBM bad-page/channel updates, reset, and process begin/end.
- `amdgpu_ras_sys_gen_seqno()` allocates sequence numbers, sharing event state across XGMI hives when present.
- `amdgpu_ras_sys_detect_fatal_event()` invokes global RAS ISR, logs a fatal seqno, and triggers unexpected-interrupt handling.
- Memory accessors `amdgpu_ras_sys_get_gpu_mem()/put_gpu_mem()` expose PSP-related buffers to rascore.
- `amdgpu_ras_sys_gpu_reset_lock()` abstracts reset semaphore control.

Dependencies:
- Uses AMDGPU reset/RAS/DPM/PSP/XGMI facilities and feeds them into `struct ras_sys_func`.

Integration role:
- This is the key host-environment adapter rascore needs to remain AMDGPU-driver-agnostic.

Risks:
- `put_gpu_mem()` is a no-op; lifetime/cleanup responsibilities stay elsewhere.
- Fatal-event seqno handling reuses last seqno during recovery, which callers must understand.

Study notes:
- Event notification is the primary coupling point between generic rascore and driver-specific side effects.
