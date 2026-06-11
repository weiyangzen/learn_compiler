# Research: sources/bpf-next/arch/um/drivers/ubd_kern.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/ubd_kern.c`
Purpose: main UML block-device driver, including device configuration, COW/backing-file management, blk-mq request submission, helper-thread IPC, and the host-side I/O loop that actually services requests.

Important symbols/configuration: `struct ubd`, `struct cow`, `struct io_thread_req`, and `struct io_desc`; boot config parsing in `ubd_setup_common()` supports flags `r/s/d/c/t` and optional `cow,backing,serial`; `ubd_open_dev()` opens backing/COW files and loads the bitmap; `ubd_add()` registers blk-mq disks and sysfs `serial`; `ubd_queue_rq()` packages requests for the helper thread; the lower half of the file is explicitly marked “not part of the kernel” and implements `do_io()` for read/write/discard/write-zeroes/flush.

Dependencies/integration: relies heavily on `cow_user.c`, `mconsole` for dynamic config/remove, platform device/sysfs registration, and a helper thread started from `ubd_user.c`.

Risks/study notes: this file mixes kernel and helper-thread code in one translation unit; the boundary comment is important because code below it must not call kernel primitives. Request completion uses pointer IPC over a nonblocking pipe and partial-read handling (`bulk_req_safe_read()`), so alignment/atomicity assumptions matter. Some error paths intentionally map host errno to block-layer status rather than propagate raw negative values.
