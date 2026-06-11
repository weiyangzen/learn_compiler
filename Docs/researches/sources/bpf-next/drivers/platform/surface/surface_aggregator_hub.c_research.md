# Research: sources/bpf-next/drivers/platform/surface/surface_aggregator_hub.c

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/surface_aggregator_hub.c`
Implements generic SSAM subsystem hubs that instantiate or remove child SSAM client devices based on SSAM connection state, currently for BAS and KIP hubs. The framework centers on `struct ssam_hub`, delayed `update_work`, hot-remove tracking, per-hub `get_state()` requests, and event observers that trigger `ssam_device_register_clients()` / `ssam_remove_clients()`. Integration is with the SSAM device bus and notifier system; the main study point is its race handling around disconnect/reconnect, especially the explicit `SSAM_HUB_HOT_REMOVED` path to recover missed reconnects.
