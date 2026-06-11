# Research: sources/bpf-next/drivers/accel/qaic/qaic_data.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/qaic/qaic_data.c`
- Purpose: implements the datapath/DBC side of QAIC: GEM BO allocation, slicing into DMA requests, queue submission, completion IRQ/poll handling, wait/perf ioctls, and DBC lifecycle.
- Important symbols/configuration: request/response queue formats (`struct dbc_req`, `struct dbc_rsp`), semaphore encoding via `ENCODE_SEM`, queue register offsets (`REQHP_OFF`, `REQTP_OFF`, `RSPHP_OFF`, `RSPTP_OFF`), module params `wait_exec_default_timeout_ms` and `datapath_poll_interval_us`, and BO/slice preparation helpers.
- Dependencies: DRM GEM/PRIME APIs, DMA mapping and SG tables, DBC ownership/state managed by control path, interrupt registration from `qaic_drv.c`, and `set_dbc_state()` sysfs notifications.
- Integration role: allocates host buffers, maps them for device DMA, constructs hardware queue elements from user slice descriptors, pushes work into per-DBC FIFOs, and completes BOs from response queue interrupts.
- Risks: many synchronization domains (`bo->lock`, `dbc->req_lock`, `dbc->xfer_lock`, SRCU channel lock), partial execute path mutates copied request descriptors, request-ID matching assumes no queue corruption, and detach/reset cleanup must preserve GEM refcounts and DMA sync ordering.
