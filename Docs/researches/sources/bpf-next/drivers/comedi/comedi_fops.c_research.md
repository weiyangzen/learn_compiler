# Research: sources/bpf-next/drivers/comedi/comedi_fops.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/comedi/comedi_fops.c`
- Purpose: main Comedi core character-device implementation covering minors, open/close, ioctl ABI, async command lifecycle, sysfs buffer controls, read/write/poll/mmap, and 32-bit compat translation.
- Important symbols: `struct comedi_file` caches per-fd subdevice routing; run-state bits `COMEDI_SRF_*`; `do_cmd_ioctl()` arms async commands; `do_bufinfo_ioctl()` is the unlocked buffer-progress path; `comedi_open()`/`comedi_close()` manage module refs and per-file cleanup.
- Concurrency/control flow: `dev->mutex` serializes most state, `dev->attach_lock` protects against detach during I/O, `s->spin_lock` guards runflags and event flags, and `run_active/run_complete` refcount/completion prevent async command teardown while users or IRQ paths still touch it.
- ABI/configuration surface: module parameters expose default buffer sizes; sysfs attrs mirror read/write buffer sizes and maxima; compat handlers translate 32-bit `COMEDI_*` ioctls to native structs.
- Integration role: ties together `comedi_buf.c`, driver attach/detach hooks, exported helper APIs, proc/sysfs/class device registration, and the user-visible `/dev/comedi*` ABI.
- Risks: the public `comedi_event()` wrapper is visibly wrong in this excerpt, recursively calling `comedi_event()` instead of `_comedi_event()`, which would recurse indefinitely if reached; detach-vs-I/O correctness depends on careful lock ordering and repeated `detach_count` revalidation; ioctl handling trusts many low-level driver callbacks for correctness.
- Study notes: trace async data flow in this order: `COMEDI_CMD` -> `do_cmd_ioctl()` -> low-level `do_cmd()` -> IRQ-side event flags -> `_comedi_event()` -> `read()`/`write()` or `COMEDI_BUFINFO`; minor allocation and sysfs plumbing are separate concerns near the bottom of the file.
