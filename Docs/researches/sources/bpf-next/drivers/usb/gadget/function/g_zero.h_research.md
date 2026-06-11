# Research: sources/bpf-next/drivers/usb/gadget/function/g_zero.h

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/g_zero.h`
- Purpose: shared declarations and tunables for Gadget Zero helper functions and its loopback/source-sink style function drivers.
- Important symbols/configuration: default queue/buffer constants (`GZERO_BULK_BUFLEN`, `GZERO_QLEN`, SS-specific queue depths), `struct usb_zero_options`, and configfs option containers `struct f_ss_opts` and `struct f_lb_opts`.
- Dependencies: USB composite framework and mutex/refcount handling in the corresponding implementation files.
- Integration role: centralizes per-function configuration fields and exposes `lb_modinit()`, `lb_modexit()`, and `disable_endpoints()` for common driver setup/teardown.
- Risks: no validation logic here; callers must enforce sane `isoc_*`, burst, and queue settings.
- Study notes: comments clarify that configfs read/write plus symlink operations require the per-options mutex to serialize access.
