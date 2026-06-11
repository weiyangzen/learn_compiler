# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_fw.c

Source group: `group-003237-bb2829fae1b8`
Grouped report: `Docs/researches/groups/group-003237-bb2829fae1b8_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_fw.c`

Purpose: core firmware-facing runtime for the `mpi3mr` Broadcom MPI3 SCSI driver. It owns controller bring-up, reset/recovery, admin/operational queue setup, IRQ/MSI-X handling, DMA-backed reply/sense/chain buffers, IOC facts/init/event flows, watchdog fault handling, persistent event log (PEL) plumbing, and generic config-page request helpers.

Important symbols/configuration:
- Module params: `poll_queues` controls io_uring poll-mode queue count; `threaded_isr_poll` enables threaded IRQ polling outside `CONFIG_PREEMPT_RT`.
- Queue/IRQ path:
  - `mpi3mr_setup_isr()`, `mpi3mr_request_irq()`, `mpi3mr_isr_primary()`, `mpi3mr_isr()`, `mpi3mr_isr_poll()`
  - `mpi3mr_process_admin_reply_q()`, `mpi3mr_process_op_reply_q()`, `mpi3mr_admin_request_post()`, `mpi3mr_op_request_post()`
  - segmented queue alloc/free via `mpi3mr_alloc_op_{req,reply}_q_segments()` and matching free helpers.
- Bring-up/reset path:
  - `mpi3mr_bring_ioc_ready()`, `mpi3mr_issue_and_process_mur()`, `mpi3mr_issue_reset()`
  - `mpi3mr_init_ioc()`, `mpi3mr_reinit_ioc()`, `mpi3mr_soft_reset_handler()`, `mpi3mr_cleanup_ioc()`
  - state/reason/type mappers: `mpi3mr_iocstate_name()`, `mpi3mr_reset_rc_name()`, `mpi3mr_reset_type_name()`.
- Firmware protocol/setup:
  - `mpi3mr_issue_iocfacts()`, `mpi3mr_process_factsdata()`, `mpi3mr_check_reset_dma_mask()`
  - `mpi3mr_issue_iocinit()`, `mpi3mr_issue_event_notification()`, `mpi3mr_enable_events()`, `mpi3mr_issue_port_enable()`
  - `mpi3mr_print_pkg_ver()`, `mpi3mr_sync_timestamp()`.
- Memory resources:
  - reply/sense pools: `mpi3mr_alloc_reply_sense_bufs()`, `mpimr_initialize_reply_sbuf_queues()`, repost helpers
  - ioctl DMA: `mpi3mr_alloc_ioctl_dma_memory()`
  - chain SG buffers: `mpi3mr_alloc_chain_bufs()`.
- Config-page access:
  - generic `mpi3mr_post_cfg_req()` / `mpi3mr_process_cfg_req()`
  - typed wrappers for device/SAS phy/SAS expander/enclosure/SAS IO unit/driver pages.

Dependencies/integration role:
- Deeply tied to `struct mpi3mr_ioc` state from `mpi3mr.h`, Linux PCI/DMA/IRQ/workqueue/SCSI subsystems, and MPI3 firmware ABI structs/register definitions.
- Calls many external driver-local helpers not shown here: event OS handling, diag buffer management, transport/template integration, host I/O flush/wait, trigger bookkeeping, enclosure/device refresh, and reply descriptor decoding (`mpi3mr_process_op_reply_desc()`).
- Acts as the central bridge between kernel SCSI midlayer requests and controller firmware queues/registers.

Risks and sharp edges:
- Heavy concurrency: queue producer/consumer indexes mix `spin_lock_irqsave`, atomics, `READ_ONCE`/`WRITE_ONCE`, completions, and watchdog/reset paths. Reset during reply processing is a major race surface.
- Reset logic is stateful and multi-stage; failures often mark controller `unrecoverable`, so incorrect timeout handling or stale queue activity can permanently disable the adapter.
- `mpi3mr_process_admin_reply_desc()` copies full reply and sense buffers into command trackers; correctness depends on `mrioc->reply_sz`/buffer sizing staying consistent across resets.
- `mpi3mr_memset_buffers()` zeroes reply buffers using `sizeof(*reply_ptr)` rather than `mrioc->reply_sz`; visible code suggests only the struct header-sized portion may be cleared.
- `mpi3mr_print_ioc_info()` checks capabilities using `facts.protocol_flags` instead of `facts.ioc_capabilities`; visible code suggests capability reporting may be wrong.
- Queue full handling depends on immediate opportunistic draining in `mpi3mr_op_request_post()`; behavior under high interrupt latency or poll-mode imbalance is important.
- Many init/config helpers treat timeout as controller fault and escalate into diag-fault/soft-reset paths, so administrative command stalls have large blast radius.

Study notes:
- Read this file as a lifecycle pipeline: `setup_resources` -> `bring_ioc_ready` -> `issue_iocfacts` -> buffer alloc -> `issue_iocinit` -> ISR reconfiguration -> op queue creation -> events/port enable.
- The driver uses admin queue commands synchronously via `mrioc->init_cmds`/`cfg_cmds`, while normal I/O completion is asynchronous through operational reply queues.
- Segmented queue support is optional and changes both DMA layout and queue creation flags; follow `enable_segqueue` branches carefully.
- Fault monitoring is split between immediate ISR/reply handling and periodic `mpi3mr_watchdog_work()`, which also detects firmware-triggered resets via `RESET_HISTORY`.
- The typed config-page readers are thin wrappers over the generic config request engine; they are good entry points for understanding MPI3 page addressing forms without reading every caller.
