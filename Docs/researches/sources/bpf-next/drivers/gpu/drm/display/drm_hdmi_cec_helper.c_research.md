# Research: sources/bpf-next/drivers/gpu/drm/display/drm_hdmi_cec_helper.c

Source group: `group-001625-9c4565ad80ce`
Grouped report: `Docs/researches/groups/group-001625-9c4565ad80ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_hdmi_cec_helper.c`
- Purpose: creates and manages a full CEC adapter for an HDMI connector, forwarding CEC core operations into connector-specific HDMI CEC callbacks.
- Important symbols: `drmm_connector_hdmi_cec_register()`, `drm_connector_hdmi_cec_received_msg()`, `drm_connector_hdmi_cec_transmit_attempt_done()`, `drm_connector_hdmi_cec_transmit_done()`. Internal storage is `struct drm_connector_hdmi_cec_data`.
- Dependencies/integration: uses the media CEC framework (`cec_allocate_adapter`, `cec_register_adapter`, `cec_received_msg`, transmit completion helpers), DRM managed cleanup (`drmm_add_action_or_reset`), and connector-owned `cec` hooks.
- Configuration/lifecycle: registration requires `funcs->init`, `enable`, `log_addr`, and `transmit`. It sets `connector->cec.data` plus `connector->cec.funcs` so generic connector code can push physical-address updates through `cec_s_phys_addr()` / `cec_phys_addr_invalidate()`.
- Risks: callback dispatch assumes `connector->cec.data` stays valid until DRMM cleanup. The unregister path calls `cec_unregister_adapter()` first, then optional `funcs->uninit()`, then frees `data`; drivers must keep hardware teardown compatible with lingering userspace CEC file descriptors as described in the comment.
- Study notes: this is the “active adapter” path, as opposed to the notifier-only helper in the next file. It is the integration point for hardware that actually transmits/receives CEC frames.
