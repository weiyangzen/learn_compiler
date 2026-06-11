# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_gem.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_gem.c`
Purpose: GEM/shmem object implementation plus submission-time BO synchronization for Lima. Key symbols: heap growth in `lima_heap_alloc()`, handle creation in `lima_gem_create_handle()`, object funcs/open/close/pin/vmap/mmap, info lookup, dependency handling (`lima_gem_add_deps()`, `lima_gem_sync_bo()`), `lima_gem_submit()`, and wait ioctl backend. Dependencies: DRM shmem helper, syncobj/sync-file APIs, DMA reservation locking, VM mapping helpers, scheduler task init/queue helpers. Integration role: provides BO allocation/mapping, per-file VM attachment, implicit/explicit synchronization, and final queueing of validated tasks. Risks/study notes: heap BOs are special and cannot be pinned/vmapped/mmaped through normal paths; submission temporarily increments VM BO mapping refs to prevent unmap during execution. Error handling is dense and worth tracing carefully.
