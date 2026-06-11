# Research: sources/bpf-next/tools/usb/ffs-aio-example/multibuff/device_app/aio_multibuff.c

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/usb/ffs-aio-example/multibuff/device_app/aio_multibuff.c`
- Purpose: FunctionFS device-side AIO example that keeps multiple write buffers in flight to a bulk IN endpoint, using eventfd notifications and libaio.
- Important symbols/config: packed FS/HS USB descriptors and strings advertise one vendor-specific interface with two bulk endpoints; `struct io_buffer` tracks arrays of `iocb`/buffers and outstanding request counts; `init_bufs()`/`delete_bufs()` manage per-buffer pools; main loop waits for `FUNCTIONFS_ENABLE`, submits `BUFS_MAX` writes for each buffer set, and drains completions with `io_getevents()`.
- Dependencies/integration: depends on FunctionFS endpoint files (`ep0`, `ep1`), Linux AIO (`libaio.h`, `io_setup/io_submit/io_getevents`), eventfd, and USB descriptor macros from `<linux/usb/functionfs.h>`.
- Risks/study notes: `ready` is not initialized before first `handle_ep0()` result; only `ep1` is opened even though descriptors advertise IN and OUT endpoints, so this example is transmit-focused; completion handling decrements `requested` on the currently tracked buffer set rather than per-request object, which is fine for serialized rotation but worth understanding.
