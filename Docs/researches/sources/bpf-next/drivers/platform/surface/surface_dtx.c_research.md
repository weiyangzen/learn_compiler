# Research: sources/bpf-next/drivers/platform/surface/surface_dtx.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/surface/surface_dtx.c`
- Purpose: Surface Book detach-system driver for SSAM/BAS; exposes a misc char device (`surface/dtx`) plus tablet-mode switch updates so userspace can request/confirm/cancel detach and consume detach events.
- Important symbols: `sdtx_device` owns SSAM controller, miscdevice, client list, delayed work, cached state, notifier; `sdtx_client` holds per-open FIFO/event state. SSAM commands are declared via `SSAM_DEFINE_SYNC_REQUEST_*` for latch operations and state queries.
- Event/data path: ACPI/EC-originated SSAM notifications are translated in `sdtx_notifier()` into `SDTX_EVENT_*` records and pushed into per-client KFIFOs via `sdtx_push_event()`. IOCTLs mirror the firmware commands and query helpers.
- Concurrency/integration: read/write locking is layered carefully (`ddev->lock`, `write_lock`, `client_lock`, per-client `read_lock`), with delayed work to reconcile stale base/mode/latch state after events, resume, or EC lag. Also registers an `input_dev` to emit `SW_TABLET_MODE`.
- Risks: `__sdtx_device_state_update_latch()` appears inconsistent with the notifier path, setting `event.e.length = sizeof(struct sdtx_base_info)` and `event.e.code = SDTX_EVENT_BASE_CONNECTION` while writing latch status; that looks like a likely event-format bug. Event buffer overruns only warn and drop data. Device-mode validity depends on empirical delays (`100ms`), so timing-sensitive regressions are possible.
- Study notes: follow lifecycle in `sdtx_device_init()`/`sdtx_device_destroy()` first, then notifier/workqueue interplay, then userspace ABI (`surface_aggregator/dtx.h`) because most semantics are translations from firmware enums.
