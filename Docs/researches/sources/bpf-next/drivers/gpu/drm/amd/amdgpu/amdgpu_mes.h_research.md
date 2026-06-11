# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.h`
Declares MES state, queue/gang/process-facing input structs, misc-op payloads, the backend function table, and the special MES lock helpers. It captures firmware BOs, per-pipe rings, VMID/HQD masks, doorbells, event-log buffers, query fences, hung-queue arrays, and cooperative-dispatch resources.

This is the interface between common MES logic, ASIC-specific MES implementations, and higher-level queue management. Important configuration includes pipe counts, version masks, aggregated doorbells, and the reclaim-safe `amdgpu_mes_lock/unlock` contract. Study note: the lock comment is operationally important; code taking MES lock must avoid acquiring unrelated reclaim-prone locks underneath.
