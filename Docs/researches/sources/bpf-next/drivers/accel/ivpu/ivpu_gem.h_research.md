# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_gem.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_gem.h`
- Purpose: BO type definition and helper API.
- Important symbols: `struct ivpu_bo`, creation/bind/unbind/ioctl APIs, helpers for VPU/CPU address translation, snoop/read-only/mappable checks.
- Dependencies/integration: shared by FW, IPC, MMU, and ioctl code.
- Risks/study notes: `cpu_to_vpu_addr()` returns `u32` while `bo->vpu_addr` is `u64`; safe use depends on the actual address space exposed to callers here.
