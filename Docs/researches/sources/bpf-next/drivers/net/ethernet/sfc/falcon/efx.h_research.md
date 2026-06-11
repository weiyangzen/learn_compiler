# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/efx.h

Source group: `group-002638-db78b025c8aa`
Grouped report: `Docs/researches/groups/group-002638-db78b025c8aa_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/efx.h`
Purpose: Falcon driver internal public header, declaring major subsystem entry points, constants, inline helpers, and filter wrappers.

Important symbols/configuration:
- Queue sizing constants: `EF4_MAX_DMAQ_SIZE`, `EF4_DEFAULT_DMAQ_SIZE`, `EF4_MIN_DMAQ_SIZE`, `EF4_MAX_EVQ_SIZE`, `EF4_MIN_EVQ_SIZE`, `EF4_TSO_MAX_SEGS`, `EF4_RXQ_MIN_ENT`, `EF4_TXQ_MIN_ENT(efx)`.
- TX/RX subsystem APIs: queue probe/init/fini/xmit/RX refill helpers.
- Filter wrapper inlines:
  - `ef4_filter_insert_filter()`, `remove_id_safe()`, `get_filter_safe()`, `count_rx_used()`, `get_rx_id_limit()`, `get_rx_ids()`.
- RFS support is compiled conditionally; when enabled, exposes `ef4_filter_rfs()` and expiration helpers.
- Global/lifecycle helpers:
  - reset, IRQ moderation, eventq start/stop, `ef4_schedule_reset()`, `ef4_update_sw_stats()`.
- Inline scheduling and detach helpers:
  - `ef4_schedule_channel()`, `ef4_schedule_channel_irq()`, `ef4_device_detach_sync()`, `ef4_rwsem_assert_write_locked()`.

Dependencies:
- Includes `net_driver.h` and `filter.h`; therefore it sits near the center of the Falcon internal API graph.
- Many declarations correspond directly to implementations in `efx.c`, `tx.c`, `rx.c`, and filter code.

Integration role:
- Serves as the shared internal contract between Falcon subsystems.
- The inline filter wrappers encapsulate delegation to `efx->type` methods while keeping call sites concise.

Risks:
- Constants here influence ABI-like behavior toward hardware rings and queue sizing; accidental changes would have broad effects.
- Inline wrappers hide dependence on populated `efx->type` methods; missing or inconsistent type ops would break many call sites.

Study notes:
- This is the best compact index of Falcon subsystem boundaries.
- Use it to map which concerns live in `efx.c` versus specialized TX/RX/filter/MTD files.
