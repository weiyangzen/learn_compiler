# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_writeback.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_writeback.c`
- Purpose: implements DRM writeback connector support for the R-Car DU by reusing VSP output memory mapping and queuing writeback jobs to the compositor.
- Important symbols: `struct rcar_du_wb_conn_state` caches validated format info; `struct rcar_du_wb_job` holds SG tables; `rcar_du_wb_prepare_job()/cleanup_job()` map/unmap framebuffer memory; `rcar_du_writeback_setup()` fills `vsp1_du_writeback_config` and queues the job.
- Dependencies/configuration: depends on DRM writeback core, connector/encoder atomic helper hooks, `rcar_du_vsp_map_fb()`, and `rcar_du_format_info()` for format validation.
- Integration role: bridges DRM writeback connector state to VSP writeback memory descriptors and completion signaling via `rcar_du_writeback_complete()`.
- Risks: only RGB formats are accepted; mode size must exactly match the CRTC mode, and writeback setup assumes `prepare_job` already installed `job->priv`.
- Study notes: the encoder helper `atomic_check` is the policy gate; actual job submission happens later from CRTC/VSP flush time.
