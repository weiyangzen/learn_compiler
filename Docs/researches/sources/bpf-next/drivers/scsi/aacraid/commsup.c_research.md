# Research: sources/bpf-next/drivers/scsi/aacraid/commsup.c

Source group: `group-003171-4af219f359d2`
Grouped report: `Docs/researches/groups/group-003171-4af219f359d2_research.md`

## `sources/bpf-next/drivers/scsi/aacraid/commsup.c`
- Purpose: core host/adapter communication layer for `aacraid`; manages FIB DMA backing, free-list allocation, queue entry setup, synchronous/asynchronous send paths, adapter-originated event handling, reset flow, host scans, and the long-lived command thread.
- Important symbols: `fib_map_alloc()`, `aac_fib_setup()`, `aac_fib_alloc[_tag]()/free()/init()`, `aac_queue_get()`, `aac_fib_send()`, `aac_hba_send()`, `aac_handle_aif()`, `aac_handle_sa_aif()`, `_aac_reset_adapter()`, `aac_reset_adapter()`, `aac_scan_host()`, `aac_command_thread()`, `aac_acquire_irq()/aac_free_irq()`.
- Dependencies: heavy use of `struct aac_dev`, `struct fib`, `struct hw_fib`, queue headers, adapter op indirection from `aacraid.h`, Linux DMA/PCI APIs, SCSI device lookup/rescan/add/remove APIs, completions, workqueues, and kthreads.
- Integration role: this is the transport-independent middle layer between SCSI/management callers and hardware-specific backends (`rx.c`, `sa.c`, `src.c`); it also converts firmware AIF notifications into Linux SCSI topology changes and coordinates full adapter reset/restart.
- Risks and study notes: multiple lock/completion races are explicit (`fib_lock`, `manage_lock`, `event_lock`, `sync_lock`); `aac_queue_get()` busy-waits if queues stay full; reset tears down and recreates DMA, IRQ, queue, and container state in one path; AIF handling is heuristic and timeout-based (`AIF_SNIFF_TIMEOUT`); host-time send uses a 32-bit seconds payload in `aac_send_hosttime()` and comments note Y2106 overflow.
