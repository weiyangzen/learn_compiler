# Research: sources/bpf-next/drivers/gpu/drm/drm_writeback.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_writeback.c`
- Purpose: DRM writeback connector support, including property setup, connector/encoder initialization, job queueing, and out-fence signaling.
- Important symbols/configuration: property creation in `create_writeback_properties()` for `WRITEBACK_FB_ID`, `WRITEBACK_PIXEL_FORMATS`, `WRITEBACK_OUT_FENCE_PTR`; init paths `drm_writeback_connector_init()`, `..._init_with_encoder()`, `drmm_writeback_connector_init()`; job lifecycle `drm_writeback_set_fb()`, `drm_writeback_prepare_job()`, `drm_writeback_queue_job()`, `drm_writeback_signal_completion()`, `drm_writeback_get_out_fence()`.
- Dependencies: DRM connector/encoder/property core, `dma_fence`, workqueues, connector helper callbacks `prepare_writeback_job` and `cleanup_writeback_job`.
- Integration role: standardizes writeback connectors as atomic DRM objects and provides fence-backed completion signaling for writeback jobs.
- Risks: job completion ordering must match queue ordering exactly; the code assumes drivers call `drm_writeback_signal_completion()` once per queued job. Property deletion is device-global and shared via `mode_config`, so init/cleanup ordering matters.
- Study notes: framebuffer ownership is intentionally one-commit scoped; userspace must use out-fences to avoid undefined overlap with later commits.
