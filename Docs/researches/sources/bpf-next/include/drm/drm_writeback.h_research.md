# Research: sources/bpf-next/include/drm/drm_writeback.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_writeback.h`
Purpose: writeback connector API for capturing display output into framebuffers. Important symbols: `drm_writeback_connector`, `drm_writeback_job`, init helpers (with internal or external encoder), `drm_writeback_set_fb`, prepare/queue/cleanup/signal helpers, and out-fence retrieval. Dependencies: connector/encoder core, workqueues, dma fences, framebuffer state. Integration role: models writeback as a connector with queued jobs and a per-connector fence timeline; risks are job queue ordering, fence signaling on all completion/error paths, and deferred framebuffer cleanup via `cleanup_work`. Study notes: treat the embedded encoder and queue/fence fields as the critical integration points.
