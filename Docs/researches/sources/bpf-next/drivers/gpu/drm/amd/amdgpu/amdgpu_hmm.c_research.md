# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_hmm.c

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_hmm.c`
- Purpose: HMM/MMU-notifier support for userptr memory in graphics and KFD/HSA paths.
- Important symbols/configuration: two invalidate callbacks (`amdgpu_hmm_invalidate_gfx` and `_hsa`), notifier registration/unregistration, `amdgpu_hmm_range_get_pages`, `amdgpu_hmm_range_valid`, and small alloc/free helpers for `struct amdgpu_hmm_range`.
- Dependencies: `mmu_interval_notifier`, `hmm_range_fault`, KFD userptr eviction, `dma_resv` waiting, and BO ownership/reference helpers.
- Integration role: keeps GPU access coherent with CPU page-table changes. GFX waits for outstanding BO work; HSA evicts user queues/BO state more aggressively.
- Risks: registration always uses `current->mm`, so caller context matters; `amdgpu_hmm_range_get_pages` can allocate large PFN arrays and loops on `-EBUSY` until a timeout; failure cleanup is manual and split across multiple labels.
- Study notes: the GFX/HSA split is the key design point. GFX invalidation blocks on reservations; HSA invalidation hands off to KFD eviction.
