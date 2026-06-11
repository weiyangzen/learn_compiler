# Research: sources/bpf-next/drivers/dma/of-dma.c

Source group: `group-001267-31e37c9b92c1`
Grouped report: `Docs/researches/groups/group-001267-31e37c9b92c1_research.md`

## `sources/bpf-next/drivers/dma/of-dma.c`
Core DT helper library for DMA controller registration, lookup, routing, and client channel requests.

- Important symbols/config:
  Global `of_dma_list` plus `of_dma_lock` track registered controllers/routers.
  `of_dma_controller_register()` and `of_dma_router_register()` install translation callbacks and controller-private data.
  `of_dma_request_slave_channel()` matches `dma-names` entries to `dmas` phandles and asks the registered controller to translate them.
- Dependencies/integration:
  This file sits between DT client nodes and controller drivers such as `mxs`, `owl`, `pl330`, `nbpf`, etc.
  Supports simple filter-based translation (`of_dma_simple_xlate`) and direct channel-id matching (`of_dma_xlate_by_chan_id`).
- Risks:
  Controller discovery is pointer-equality on `device_node *`; stale/unfreed registrations would directly affect lookup.
  Router translation allocates route data before resolving the downstream controller, so cleanup paths matter.
  `of_dma_request_slave_channel()` returns `-EPROBE_DEFER` when the controller is not yet registered, which can hide “not found” vs “not ready” until integration is checked carefully.
- Study notes:
  Round-robin starting index (`last_index`) spreads requests across duplicate `dma-names`.
  The router path is worth tracing separately: translated `dma_spec` is produced first, then a real controller xlate is invoked, then optional `device_router_config()` runs on the resulting channel.
