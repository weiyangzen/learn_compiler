# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_gem.c

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_gem.c`
- Purpose: GEM/MMU/scheduler bring-up and core hardware cache/reset helpers.
- Key symbols: `v3d_init_hw_state`, `v3d_reset`, `v3d_reset_sms`, `v3d_invalidate_caches`, `v3d_clean_caches`, `v3d_gem_init/destroy`, hugepage mount init.
- Dependencies/integration: programs hardware registers, page table base, scheduler queues/stats, transparent hugepage backing, and interacts with IRQ/MMU/perfmon subsystems.
- Risks: reset path must coordinate IRQ disable, MMU reprogramming, perfmon stop, and cache state; cache clean/flush sequences are version-sensitive and serialized with `cache_clean_lock`.
