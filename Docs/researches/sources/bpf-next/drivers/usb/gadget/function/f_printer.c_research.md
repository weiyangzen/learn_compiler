# Research: sources/bpf-next/drivers/usb/gadget/function/f_printer.c

Source group: `group-003417-e2c63fcad193`
Grouped report: `Docs/researches/groups/group-003417-e2c63fcad193_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_printer.c`
- Purpose: implements a USB printer gadget function with a userspace-facing character device, so a daemon can service printer-class traffic over ordinary file I/O.
- `struct printer_dev` is the central state holder: endpoints, request free/active/completed lists, waitqueues, current RX cursor, printer status/reset flags, char-device metadata, queue length, PnP string pointer, and embedded `usb_function`.
- USB side is a standard printer-class interface with two bulk endpoints and FS/HS/SS descriptor tables. `printer_func_setup()` handles class requests `GET_DEVICE_ID`, `GET_PORT_STATUS`, and `SOFT_RESET`; `gprinter_req_match()` filters matching ep0 requests early.
- File operations provide the userspace bridge: `printer_read()` drains completed RX requests with partial-buffer carryover; `printer_write()` chunks writes into queued TX requests; `printer_fsync()` waits for `tx_reqs_active` to drain; `printer_poll()` advertises RX/TX readiness; `printer_ioctl()` gets/sets printer status.
- Bind path: `printer_func_bind()` allocates interface/endpoint descriptors, preallocates `q_len` TX and RX requests, creates a class device `g_printerN`, and registers a char device. Configfs instance options expose `pnp_string` and `q_len`.
- Instance management uses an `ida`-allocated minor space (`PRINTER_MINORS = 4`) plus `gprinter_setup()` / `gprinter_cleanup()` for class and chrdev-region lifetime. `gprinter_alloc()` copies instance options into a fresh `printer_dev`.
- Integration role: combines composite USB function logic, configfs configuration, device node creation, and bidirectional request queueing; depends on `u_printer.h`/`linux/usb/g_printer.h`.
- Risks/study notes: `printer_soft_reset()` has a suspicious loop that iterates `rx_reqs_active` but takes entries from `rx_buffers.next`; `printer_open()` always `kref_get()`s even on the `-EBUSY` path; request/list choreography is nontrivial and worth tracing carefully when studying reset/error behavior.
