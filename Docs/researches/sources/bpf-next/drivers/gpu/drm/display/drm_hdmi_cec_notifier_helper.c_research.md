# Research: sources/bpf-next/drivers/gpu/drm/display/drm_hdmi_cec_notifier_helper.c

Source group: `group-001625-9c4565ad80ce`
Grouped report: `Docs/researches/groups/group-001625-9c4565ad80ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_hdmi_cec_notifier_helper.c`
- Purpose: registers a CEC notifier instead of a full adapter, for connectors that only need to publish HDMI physical-address changes to some other CEC owner.
- Important symbols: `drmm_connector_hdmi_cec_notifier_register()` and the notifier-backed `drm_connector_cec_funcs` with `.phys_addr_set` / `.phys_addr_invalidate`.
- Dependencies/integration: uses `cec_notifier_conn_register()`, `cec_notifier_set_phys_addr()`, and `cec_notifier_phys_addr_invalidate()`. Stores the notifier directly in `connector->cec.data`.
- Lifecycle: registration fills connector info from DRM, installs connector CEC funcs under `connector->cec.mutex`, and registers a DRMM cleanup action that calls `cec_notifier_conn_unregister()`.
- Risks: this helper only covers physical-address propagation; it does not provide transmit/receive capability or any adapter-facing callbacks. Users of `connector->cec.data` must know whether it currently holds notifier or adapter-private data.
- Study notes: use this when CEC transport is implemented elsewhere but HDMI connector hotplug/EDID changes still need to update the CEC topology state.
