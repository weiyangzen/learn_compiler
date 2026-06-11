# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_log_ring.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_log_ring.c`
Purpose: in-memory batched RAS event log built on a mempool plus radix tree. Important symbols: `ras_log_ring_sw_init/fini`, `ras_log_ring_create_batch_tag`, `ras_log_ring_add_log_event`, `ras_log_ring_get_batch_records`, `ras_rma_aca_reg`; depends on `ras_core_get_utc_second_timestamp`, `ras_core_get_device_system_info`, and radix-tree/mempool primitives; integration role is the source for later CPER export and batched event inspection; risks: under pressure it silently evicts older logs (`ras_log_ring_delete_data`), RMA events synthesize ACA registers rather than reading hardware state, and the mempool minimum is very large (`RAS_LOG_MEMPOOL_SIZE` entries).
