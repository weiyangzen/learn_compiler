# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_hw.c

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_hw.c`
Purpose: core EFCT hardware/firmware interface for Broadcom FC adapters. It owns SLI4 mailbox commands, queue/event processing, HW IO object lifecycle, DMA-backed buffer setup, link events, stats queries, firmware writes, and reset/teardown.

Important symbols/configuration:
- `efct_hw_setup()` seeds `struct efct_hw`: mempools, list heads, queue entry sizing, CPU/EQ sizing, `n_io`, `n_sgl`, link callback, dump size probe.
- `efct_hw_init()` is the operational bring-up path: `sli_init()`, queue creation/mapping, RX buffer allocation/posting, FCFI/MRQ registration, request-tag pool, HW IO pool, loop-map DMA, queue arming, active-state transition.
- Mailbox path: `efct_hw_command()`, `efct_hw_command_process()`, `efct_hw_command_cancel()`, `efct_issue_mbox_rqst()`.
- IO lifecycle: `efct_hw_io_alloc()`, `efct_hw_io_free[_internal]()`, `efct_hw_io_abort()`, `efct_hw_wq_process_io()`, `efct_hw_wq_process_abort()`.
- Data path helpers: `efct_hw_io_init_sges()`, `efct_hw_io_add_sge()`, `efct_hw_io_send()`, `efct_hw_bls_send()`, `efct_els_hw_srrs_send()`, `efct_hw_send_frame()`.
- Event path: `efct_hw_cb_link()`, `__efct_read_topology_cb()`, `efct_hw_eq_process()`, `efct_hw_cq_process()`, `efct_hw_wq_process()`, `efct_hw_xabt_process()`.
- Stats/admin: `efct_hw_get_link_stats()`, `efct_hw_get_host_stats()`, `efct_hw_firmware_write()`, `efct_hw_port_control()`, `efct_hw_reset()`, `efct_hw_teardown()`.

Dependencies:
- Strongly coupled to `sli4.h` command builders/parsers (`sli_*`) and Linux DMA/mempool/list/lock primitives.
- Calls upward into discovery/transport code via `efc_domain_cb()`, `efc_dispatch_frame()`-adjacent flows, and LIO/scsi-facing code through callbacks.
- Uses queue constructors from `efct_hw_queues.c` and unsolicited RX processing from `efct_unsol.c`.

Integration role:
- This is the adapter execution engine beneath target/initiator logic. All higher-level SCSI/FCP work eventually becomes WQEs, mailbox commands, or RX buffer reposts here.

Risks:
- Many allocation-error paths leak partially initialized state unless later teardown is guaranteed; e.g. `efct_hw_setup_io()` and `efct_hw_rx_buffer_alloc()` have partial-failure cleanup gaps.
- Concurrency is subtle: mailbox pending/head lists, `abort_in_progress`, `xbusy`, and WQ pending/abort-requeue logic depend on precise lock/refcount ordering.
- `efct_hw_io_lookup()` assumes XRIs map densely into `hw->io[]`; bad firmware/resource assumptions would index unsafely.
- Some callbacks ignore or collapse detailed failure modes; several async helpers always return `-EIO` externally.

Study notes:
- Read in order: setup/init, queue event loop, HW IO lifecycle, abort path, teardown/reset.
- Track three resource namespaces separately: mailbox command contexts, request tags, and XRIs/HW IOs.
- The code distinguishes exchange ownership with `xbusy` and uses XABT completion to defer free when firmware still owns the exchange.
