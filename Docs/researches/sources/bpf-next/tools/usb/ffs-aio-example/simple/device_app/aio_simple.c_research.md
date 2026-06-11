# Research: sources/bpf-next/tools/usb/ffs-aio-example/simple/device_app/aio_simple.c

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/usb/ffs-aio-example/simple/device_app/aio_simple.c`
- Purpose: simpler FunctionFS AIO example that keeps one asynchronous write on endpoint 1 and one asynchronous read on endpoint 2 active at a time.
- Important symbols/config: descriptor/string blocks mirror the multibuffer example; local `cpu_to_le16/32` macros are defined because static initializers cannot use runtime functions; main loop watches `ep0` and eventfd, submits `io_prep_pwrite()` for IN and `io_prep_pread()` for OUT when not already pending, and clears `req_in`/`req_out` from completion events.
- Dependencies/integration: uses FunctionFS, Linux AIO, eventfd, poll/select, and two data endpoints (`ep1`, `ep2`); host companion expects both directions active.
- Risks/study notes: `ready` is likewise uninitialized before first enable event; buffer contents are never initialized or interpreted, so this is transport plumbing only; completion dispatch identifies requests by `e[i].obj->aio_fildes`, tightly coupling logic to libaio internals.
