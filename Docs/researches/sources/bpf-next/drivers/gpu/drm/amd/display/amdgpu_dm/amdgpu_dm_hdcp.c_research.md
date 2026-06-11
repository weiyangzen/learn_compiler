# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_hdcp.c

Source group: `group-001375-9515705b1532`
Grouped report: `Docs/researches/groups/group-001375-9515705b1532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_hdcp.c`
- Purpose: bridges AMD DM display objects to the modular HDCP engine and PSP-backed secure services. It manages HDCP display/link registration, workqueue-driven event processing, content-protection property updates, and SRM persistence via sysfs.
- Important symbols:
  - Low-level transport adapters: `lp_write_i2c`, `lp_read_i2c`, `lp_write_dpcd`, `lp_read_dpcd`, and atomic poll-read wrappers populate `mod_hdcp_ddc_funcs`.
  - PSP SRM helpers: `psp_get_srm()` and `psp_set_srm()` exchange SRM blobs with the HDCP trusted application.
  - Event pipeline: `process_output()` interprets `mod_hdcp_output` and schedules/cancels `callback_dwork`, `watchdog_timer_dwork`, and `property_validate_dwork`.
  - Connector lifecycle: `hdcp_update_display()`, `hdcp_remove_display()`, `hdcp_reset_display()`, `update_config()`.
  - Sysfs binary attribute `hdcp_srm` uses `srm_data_write()` / `srm_data_read()` for persistent SRM import/export.
- Dependencies:
  - `mod_hdcp` library types/functions, PSP TA shared-memory interfaces (`ta_hdcp_shared_memory`, `psp_hdcp_invoke`, DTM TA for ASSR), DRM content-protection helpers, and DM connector/link metadata.
  - Workqueue and delayed-work infrastructure are central; each link gets its own `hdcp_workqueue` instance with shared SRM buffers.
- Integration role: this is the DM-side HDCP orchestrator. It converts stream config changes from CP/PSP into `mod_hdcp_add_display` / `mod_hdcp_update_display` calls and feeds HDCP status back into DRM connector properties.
- Risks:
  - Locking is intricate: per-link `mutex`, connector state access, and `connection_mutex` interact with delayed work and CPIRQ callbacks.
  - `event_property_update()` waits up to `10 * HZ` on commit completion while holding `connection_mutex`; that is deliberate but expensive and deadlock-sensitive if surrounding assumptions change.
  - SRM sysfs writes intentionally accept partial writes and only validate after the final chunk; this is documented, but failure modes are easy to misunderstand.
  - `link_lock()` bulk-locks all link workqueue mutexes around SRM access, so long sysfs operations serialize all HDCP links.
- Study notes:
  - The file is a good map of how AMD’s `mod_hdcp` state machine is embedded into DRM connector semantics.
  - `update_config()` shows how DM derives `mod_hdcp_link` capabilities from `cp_psp_stream_config`, including DP2/USB4/MST/ASSR and locality-check policy.
  - `enable_assr()` is a narrower PSP/DTM hook for topology-side secure setup, separate from ordinary HDCP auth.
