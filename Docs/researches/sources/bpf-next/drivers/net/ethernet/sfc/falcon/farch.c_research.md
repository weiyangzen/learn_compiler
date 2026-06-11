# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/farch.c

Source group: `group-002639-76dcc9f60743`
Grouped report: `Docs/researches/groups/group-002639-76dcc9f60743_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/farch.c`
- Purpose: Falcon-architecture common low-level implementation shared by Falcon-family NIC types. It provides descriptor/event queue setup, TX/RX doorbells, flush/drain orchestration, interrupt handling, event decoding, SRAM/buffer-table programming helpers, and Falcon filter-table management.
- Important symbols/config:
  - Descriptor cache tuning: `TX_DC_ENTRIES`, `RX_DC_ENTRIES`, related `_ORDER` constants.
  - Special-buffer lifecycle: `ef4_alloc_special_buffer()`, `ef4_init_special_buffer()`, `ef4_fini_special_buffer()`, `ef4_free_special_buffer()`.
  - TX/RX queue operations: `ef4_farch_tx_probe/init/write/fini/remove`, `ef4_farch_rx_probe/init/write/fini/remove`, `ef4_farch_tx_limit_len()`.
  - Event processing: `ef4_farch_ev_probe/init/process/read_ack/fini/remove`, plus generated “magic” events for self-test/refill/drain.
  - Interrupts: `ef4_farch_irq_enable_master()`, `ef4_farch_irq_disable_master()`, `ef4_farch_irq_test_generate()`, `ef4_farch_legacy_interrupt()`, `ef4_farch_msi_interrupt()`, `ef4_farch_fatal_interrupt()`.
  - Filter subsystem: `struct ef4_farch_filter_spec/table/state`, `ef4_farch_filter_insert/remove/get/restore/update_rx_scatter`, hash/probe/increment helpers.
  - Conditional RFS acceleration under `CONFIG_RFS_ACCEL`.
- Dependencies/integration:
  - Called via `struct ef4_nic_type` hooks populated in `falcon.c`.
  - Operates on core driver abstractions (`ef4_nic`, `ef4_channel`, `ef4_tx_queue`, `ef4_rx_queue`) and uses shared helpers such as `ef4_rx_packet()`, `ef4_xmit_done()`, `ef4_schedule_reset()`, `ef4_schedule_channel_irq()`.
  - Programs hardware tables/registers using `farch_regs.h` offsets and `ef4_*` access macros.
- Risks/fragile areas:
  - Queue flush logic is concurrency-heavy: `active_queues`, `rxq_flush_pending`, `rxq_flush_outstanding`, generated drain events, and wait queues must stay consistent across timeouts and FLR recovery.
  - Event processing assumes strict ring semantics; RX bad-index handling escalates to reset on sequence loss.
  - Filter insertion is open-addressed hashing with per-type search limits and priority replacement rules; bugs here can cause false `-EBUSY`, stale search limits, or wrong filter precedence.
  - TX length limiting includes hardware bug workarounds (`EF4_WORKAROUND_5391`) and 4K-boundary constraints; packet DMA segmentation depends on this.
  - Fatal interrupt handling disables bus mastering and rate-limits repeated recovery before full disable; this is a key failure containment path.
- Study notes:
  - The file is split cleanly into queue/buffer plumbing, event/interrupt handling, then filter management; reading in that order works well.
  - Generated driver events are central to draining/refilling without direct synchronous queue teardown.
  - Filter ID encoding is intentionally ordered by RX match priority; that matters for NFC/user-visible semantics.
  - In the visible probe logic, RX IP filter table setup is explicit for B0; other table sizing/availability is not shown in this excerpt, so conclusions about full filter coverage should stay local to the visible code.
