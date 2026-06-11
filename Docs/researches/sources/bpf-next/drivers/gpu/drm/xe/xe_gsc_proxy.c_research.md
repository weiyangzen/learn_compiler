# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gsc_proxy.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gsc_proxy.c`
Purpose: implements the software proxy that relays GSC messages to/from CSME through the MEI component. Important symbols/config: `proxy_query()`, `validate_proxy_header()`, `xe_gsc_proxy_request_handler()`, `xe_gsc_proxy_start()`, `xe_gsc_proxy_irq_handler()`, `GSC_PROXY_*` buffer sizing, 20s component-bind wait, and component bind/unbind callbacks. Dependencies/integration: uses the GSC packet-submit path, shared proxy BO/memory, HECI2 interrupt control, Linux component framework, and Intel `i915_gsc_proxy_component` ops. Risks/study: synchronous polling for component bind can sleep for a long time, proxy header validation is the main safety boundary, only root-tile / no-multitile support is assumed, and start/stop ordering is delicate because work may race module load/unload.
