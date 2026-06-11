# Research: sources/bpf-next/drivers/s390/cio/ccwreq.c

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/ccwreq.c`
Purpose: internal CCW request execution engine for `ccw_device` private requests, including path selection, retries, interrupt completion, timeout, and cancel handling.

- Important symbols: `lpm_adjust()` shifts a logical path mask until it intersects available paths; `ccw_request_start()` initializes retry/path state; `ccwreq_do()` issues `cio_start()` / `cio_clear()` and rotates paths; `ccw_request_handler()` maps IRB status to restart/next-path/finish; `ccw_request_timeout()` marks final timeout via `req->drc = -ETIME`.
- Dependencies: `ccw_request` fields in `cdev->private->req`, per-device DMA IRB buffer, low-level CIO ops (`cio_start`, `cio_clear`), sense handling via `ccw_device_accumulate_and_sense()`, driver `uc_handler`, request `filter` and `check` callbacks.
- Integration role: this is the common retry/state layer used by higher-level device state-machine steps such as sense/verify/disband flows declared in `device.h`.
- Risks: callback-driven control flow is subtle; `req->drc` can override later errors except `-ENODEV`; `singlepath` uses a special `0x8080` retry mask trick that is easy to misread; timeout path depends on later clear interrupt to complete unless clear fails immediately.
- Study notes: trace the status lattice `IO_RUNNING/IO_DONE/IO_REJECTED/IO_PATH_ERROR/IO_STATUS_ERROR/IO_KILLED`; watch how `cancel` only changes final `IO_KILLED` handling.
