# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_perfmon.h

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_perfmon.h`
Purpose: public perfmon interface. It defines the kernel-side perfmon request payload and exported query/validate/process functions.
Important symbols/config: `struct etnaviv_perfmon_request` with `flags`, `domain`, `signal`, `sequence`, `bo_vma`, and `offset`; prototypes for domain/signal queries and submit-time validation. Dependencies are DRM UAPI structs referenced by the function signatures.
Integration role: used by submit code to stage PM requests and by GPU sync-point code to execute them. Risks/study notes: `offset` semantics should be traced carefully against `etnaviv_perfmon_process()` because visible code does not document whether it is byte- or word-based.
