# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_mmu.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_mmu.h`
Purpose: MMU public interface. Important symbols: lifecycle hooks plus TLB flush, VM switch, and page-fault resume. Integration role: consumed by device and scheduler/execution code. Study note: VM switching is explicit per-IP, matching Lima’s separate GP/PP MMUs.
