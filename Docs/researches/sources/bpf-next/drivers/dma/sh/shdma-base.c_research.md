# Research: sources/bpf-next/drivers/dma/sh/shdma-base.c

Source group: `group-001270-04e5defda458`
Grouped report: `Docs/researches/groups/group-001270-04e5defda458_research.md`

## `sources/bpf-next/drivers/dma/sh/shdma-base.c`
- **Purpose:** common DMAengine base library for SH-family DMA controllers. It centralizes descriptor allocation, submission, callback/ack handling, PM coordination, slave-ID ownership, and threaded IRQ flow behind a controller-specific `shdma_ops` vtable.
- **Core model:** descriptors move through `DESC_IDLE`, `DESC_PREPARED`, `DESC_SUBMITTED`, `DESC_COMPLETED`, and `DESC_WAITING`. A single user-visible transfer may be represented by a chain of `shdma_desc` chunks on `ld_queue`.
- **Key entry points:** `shdma_tx_submit()` assigns cookies, moves prepared chunks to the queue, and manages runtime PM/setup before the first transfer. `shdma_prep_sg()` converts memcpy or slave SG into a descriptor chain using `shdma_add_desc()`.
- **Completion logic:** `__ld_cleanup()` is the heart of the library. It updates `completed_cookie`, invokes callbacks only on the last chunk, propagates ack state across hidden chunks, reuses cyclic descriptors, powers channels down when queues empty, and restarts pending work.
- **Slave handling:** `shdma_setup_slave()` and `shdma_chan_filter()` coordinate DT and non-DT slave selection using the global `shdma_slave_used` bitmap, preventing duplicate slave allocation across channels.
- **Integration role:** `shdma_init()` installs the common DMAengine ops (`alloc/free resources`, `prep_*`, `terminate_all`, `tx_status`, `issue_pending`) and validates the controller-specific `shdma_ops`. `shdma_request_irq()`, `shdma_chan_probe()`, and `shdma_reset()` are exported helpers for concrete drivers.
- **Visible risks:** descriptor-chain semantics depend on list adjacency and sentinel cookies like `-EBUSY/-EINVAL/-ENOSPC`, which is non-obvious and easy to break. PM state transitions deliberately drop the channel lock around `pm_runtime_get()`, so the state machine must be read carefully. `tx_status()` reports progress mostly from queue membership, not precise byte residue.
- **Study notes:** this file is the abstraction layer for `shdmac.c`. Read it as an ownership/state machine library rather than a hardware driver.
