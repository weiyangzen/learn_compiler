# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_error.c

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_error.c`
- Purpose: async AIE error-event ingestion and decoding. It allocates per-column async event buffers, registers them with firmware, decodes raw error records, updates last-error state, and re-arms event delivery.
- Important symbols: `struct async_event` / `async_events`, XAIE-derived enums and lookup tables mapping event IDs to `aie_error_category`, worker `aie2_error_worker()`, registration callback `aie2_error_async_cb()`, setup/teardown `aie2_error_async_events_alloc/free()`, and query helper `aie2_get_array_async_error()`.
- Dependencies/integration: uses AIE2 message registration (`aie2_register_asyn_event_msg()`), DMA/message buffers from `aie2_alloc_msg_buffer()`, a per-device ordered workqueue, and device error-report storage `ndev->last_async_err`.
- Risks: event decoding tables are hardcoded protocol knowledge; firmware changes would silently misclassify errors. The worker re-registers async events after processing, so failures there can permanently stop reporting. `err_col` is stored in a 32-bit bitmap, assuming fewer than 32 columns.
- Study notes: this code intentionally ports device-specific XAIE metadata into the driver rather than querying it. `MAX_AIE2_STATUS_CODE` is also used as a local “uninitialized/idle” sentinel in `resp.status`.
