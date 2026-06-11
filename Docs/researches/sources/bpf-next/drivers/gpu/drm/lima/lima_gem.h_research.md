# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_gem.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_gem.h`
Purpose: GEM object type and public memory-management API. Important symbols: `struct lima_bo` extends `drm_gem_shmem_object` with a lock, VA list, and `heap_size`; inline conversions/helpers; declarations for heap alloc, object creation, submit/wait/info. Integration role: shared by GEM, VM, and execution code. Study note: `heap_size` is central to GP heap-recovery behavior.
