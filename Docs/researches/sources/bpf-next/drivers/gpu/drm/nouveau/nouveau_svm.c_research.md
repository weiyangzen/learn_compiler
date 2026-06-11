# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_svm.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_svm.c`
Purpose: implements nouveau shared virtual memory support, including per-client SVM VMM setup, MMU notifier invalidation, replayable GPU fault buffering, HMM/device-exclusive fault resolution, and fault replay/cancel. Important symbols: `nouveau_svmm_init/bind/fini/join/part`, `nouveau_svm_init/fini/suspend/resume`, `nouveau_svm_fault()`, `nouveau_range_fault()`, `nouveau_atomic_range_fault()`, `nouveau_hmm_convert_pfn()`, and fault buffer ctor/dtor helpers. Dependencies/integration: depends on `mmu_notifier`, `mmu_interval_notifier`, HMM, `nvif_vmm` PFN map ioctls, DMEM migration, and a global `drm->svm` instance mapping channel instance IDs to `nouveau_svmm`. Risks/study notes: concurrency is subtle around notifier sequencing and `svmm->mutex`; `atomic` and `replay` state variables in the fault loop appear reused across iterations, so their scope/effect is worth auditing carefully.
