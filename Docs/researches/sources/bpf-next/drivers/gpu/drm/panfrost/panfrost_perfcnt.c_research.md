# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_perfcnt.c

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_perfcnt.c`
- Purpose: implements Panfrost userspace performance-counter lifecycle: init/fini, per-file enable/disable, sample dump, and cleanup on file close.
- Important symbols: `struct panfrost_perfcnt` tracks the active owner, mapped GEM buffer, CPU vmap, buffer size, mutex, and completion; `panfrost_perfcnt_dump_locked()` programs `GPU_PERFCNT_BASE_*`, triggers `GPU_CMD_PERFCNT_SAMPLE`, and waits for interrupt-driven completion; `panfrost_perfcnt_enable_locked()` allocates a shmem BO, maps it into the caller MMU AS, clears counters/caches, enables block masks, and handles Bifrost counter-set selection plus HW issue `8186`.
- Dependencies/integration: tied to DRM file private state, Panfrost GEM/MMU mapping helpers, runtime PM, GPU register writes from `panfrost_regs.h`, and IRQ callbacks `panfrost_perfcnt_sample_done()` / `panfrost_perfcnt_clean_cache_done()` that complete the dump sequence.
- Risks/study notes: single-owner design enforced by `perfcnt->user` means cross-process contention returns `-EBUSY`; timeouts are hardcoded to 1s and propagate as `-ETIMEDOUT`; buffer sizing depends on GPU feature topology and differs sharply between v4 and older layouts; correctness relies on strict enable/dump/disable ordering under `perfcnt->lock`.
