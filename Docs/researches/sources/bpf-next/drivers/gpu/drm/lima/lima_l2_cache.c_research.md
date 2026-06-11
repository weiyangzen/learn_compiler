# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_l2_cache.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_l2_cache.c`
Purpose: L2 cache IP init/resume and flush support. Key symbols: `lima_l2_cache_wait_idle()`, `lima_l2_cache_flush()`, `lima_l2_cache_hw_init()`, and `lima_l2_cache_init()` version/size reporting. Dependencies: register polling, per-IP spinlock, and device/IP topology knowledge. Integration role: initializes and flushes cache blocks used by GP/PP pipes. Risks/study notes: `l2_cache2` existence is inferred from PP4-7 presence, so discovery is topology-sensitive; suspend/fini are empty because hardware teardown appears unnecessary.
