# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_base.c

Source group: `group-003242-019d3c3596a9`
Grouped report: `Docs/researches/groups/group-003242-019d3c3596a9_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_base.c`

Purpose: core transport/runtime layer for the `mpt3sas` HBA driver. It owns controller bring-up/teardown, PCI/MMIO resource mapping, DMA pool allocation, request/reply queue setup, interrupt/MSI-X plumbing, firmware handshakes/resets, watchdog fault handling, and generic request/SGL construction used by higher SCSI/control paths.

Important symbols/configuration:
- Global/module knobs: `max_queue_depth`, `max_sgl_entries`, `msix_disable`, `smp_affinity_enable`, `max_msix_vectors`, `irqpoll_weight`, `mpt3sas_fwfault_debug`, `perf_mode`, `poll_queues`.
- Callback dispatch: `mpt_callbacks[]`, `mpt3sas_base_register_callback_handler()`, `_base_get_cb_idx()`.
- Lifecycle entry points: `mpt3sas_base_attach()`, `mpt3sas_base_detach()`, `mpt3sas_base_map_resources()`, `mpt3sas_base_free_resources()`.
- Reset/state machine: `mpt3sas_base_make_ioc_ready()`, `_base_diag_reset()`, `_base_send_ioc_reset()`, `mpt3sas_base_hard_reset_handler()`, `_base_make_ioc_operational()`, `_base_wait_on_iocstate()`.
- Interrupt/reply path: `_base_process_reply_queue()`, `_base_interrupt()`, `_base_irqpoll()`, `_base_enable_msix()`, `_base_assign_reply_queues()`, `mpt3sas_blk_mq_poll()`.
- DMA/SGL builders: `_base_build_sg*()`, `_base_build_nvme_prp()`, `base_make_prp_nvme()`, `_base_allocate_*_pool()`.
- Internal command helpers: `mpt3sas_base_get_smid*()`, `mpt3sas_base_free_smid()`, `_base_put_smid_*()`.

Dependencies:
- Linux kernel subsystems: PCI, DMA API/dma pools, SCSI midlayer, blk-mq/io_uring poll hooks, workqueues, kthreads, irq_poll, completions, spinlocks/mutexes.
- Firmware ABI types/macros from `mpt3sas_base.h` and MPI2/MPI25/MPI26 message layouts.
- Strong cross-file coupling to `mpt3sas_scsih_*`, `mpt3sas_ctl_*`, `mpt3sas_config_*`, trigger/coredump helpers, and logging macros like `ioc_info/ioc_err`.

Integration role:
- This is the driver’s “base” engine underneath transport/discovery/control code.
- It translates kernel I/O objects into firmware request descriptors and SGL/PRP layouts.
- It owns all queue memory visible to firmware: request frames, reply frames, reply free queues, reply post queues, chain buffers, sense buffers, PCIe SGL buffers.
- It mediates all controller mode changes: initial facts fetch, IOC init, event registration, port enable, steady-state watchdog, and recovery after faults/timeouts.

Notable implementation details:
- Supports multiple firmware generations and feature modes:
  - MPI2 vs MPI25/MPI26 SGL format selection.
  - Atomic request descriptors on newer Aero hardware.
  - MSI-X, combined reply queues, reply descriptor post queue arrays, high-IOPS queues, io_uring poll queues.
  - NVMe native PRP construction for PCIe/NVMe devices.
  - mCPU endpoint mode clones request/reply data into BAR0/MMIO-visible memory.
- Queue/depth sizing is dynamic from `IOC Facts`, module params, crash-kernel mode, and FW limits; retries can fall back to 32-bit DMA or reduced queue depth.
- Reset flow is layered: soft message-unit reset when possible, otherwise host-diagnostic “big hammer” diag reset, followed by IOC facts refresh and re-init.

Risks / code-review notes:
- Extremely stateful and concurrency-heavy: mixes mutexes, spinlocks, atomic flags, busy-waits, completions, workqueues, and interrupt context. Any change risks deadlocks or double-completion.
- Memory/ABI correctness is critical: many paths manually compute BAR0 offsets, queue DMA addresses, chain offsets, PRP list boundaries, and 32-bit truncation assumptions.
- Multiple fallback/retry loops mutate global adapter state (`use_32bit_dma`, `hba_queue_depth`, reply queue counts); failures can leave partially initialized structures if cleanup is incomplete.
- Polling paths use CPU spinning (`udelay`, `cpu_relax`, doorbell loops), so regressions can become latency or watchdog issues under fault conditions.
- Visible logic concern: `_base_static_config_pages()` calls `_base_check_for_trigger_pages_support(ioc, &tg_flags)` but later compares `tg_flags == -EFAULT`; `tg_flags` is filled as trigger flags, not a return code. That branch is worth verifying against intended trigger-page update behavior.
- Logging/debug code is operationally significant: `mpt3sas_fwfault_debug` can intentionally halt/panic the system.

Study notes:
- Read this file as five layers: setup/resources, DMA/SGL building, interrupt/reply processing, firmware command/reset plumbing, then attach/detach orchestration.
- Track the main data structures on `struct MPT3SAS_ADAPTER`: queue depths, DMA pool pointers, callback indices, command trackers, reply queue list, and function pointers selected per hardware generation.
- The key bring-up chain is:
  `attach -> map_resources -> get_ioc_facts -> allocate_memory_pools -> make_ioc_ready -> get_port_facts -> make_ioc_operational`.
- The key recovery chain is:
  watchdog/timeout -> `mpt3sas_base_hard_reset_handler()` -> `make_ioc_ready()` -> `get_ioc_facts()` -> `make_ioc_operational()`.
