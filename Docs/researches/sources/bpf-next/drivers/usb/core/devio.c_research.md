# Research: sources/bpf-next/drivers/usb/core/devio.c

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/core/devio.c`
- Purpose: usbfs userspace I/O engine for `/dev/bus/usb/*` character devices, supporting descriptor reads, synchronous control/bulk transfers, async URBs, mmap’d DMA buffers, interface claiming, reset/config ioctls, streams, and suspend controls.
- Important symbols: `usb_dev_state`, `usb_memory`, `async`, `usbdev_file_operations`, `usbfs_driver`, `usbfs_memory_mb`, `usbfs_snoop`, `usbdev_open/release`, `usbdev_mmap`, `usbdev_do_ioctl`, `proc_do_submiturb`, async completion/reaping, and notifier-driven disconnect cleanup.
- Dependencies/config: built on usbcore internals, usbfs UAPI (`usbdevice_fs.h`), HCD buffer helpers, cdev registration, security/cred/pid tracking, scatter-gather, compat ioctls, and PM hooks via `MAYBE_CAP_SUSPEND`.
- Integration role: this is the main boundary where unprivileged or privileged userspace talks directly to USB devices. It claims interfaces using a dedicated `usbfs_driver`, marshals URBs, tracks outstanding async work, and enforces some access and memory limits.
- Risks: highest-risk areas are user-controlled buffer lengths and descriptors, async lifetime/concurrency (`ps->lock`, pending/completed lists, disconnect races), mmap’d DMA ownership, privilege dropping, and cross-driver interference through interface claiming/reset/configuration ioctls.
- Study notes: separate the file into four concerns: state/lifetime, memory accounting and mmap, synchronous transfer helpers, and async URB machinery. The key ABI surface is the large `USBDEVFS_*` ioctl switch in `usbdev_do_ioctl()`.
