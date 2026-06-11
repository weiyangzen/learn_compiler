# Research: sources/bpf-next/drivers/media/rc/imon.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/imon.c`
- Large USB driver for newer SoundGraph iMON devices, covering IR receive, panel/knob keys, optional mouse/touch input, and VFD/LCD display I/O via character devices and sysfs.
- Central state lives in `struct imon_context`; key integration functions are protocol switching (`imon_ir_change_protocol()`), packet parser (`imon_incoming_packet()`), device setup (`imon_init_intf0()`, `imon_init_intf1()`, `imon_init_rdev()`), display writes (`vfd_write()`, `lcd_write()`), and USB probe/disconnect paths.
- Depends heavily on USB core, rc-core, input subsystem, sysfs, timers, mutex/spinlock/RCU/refcount primitives, and static device tables keyed by vendor/product IDs and front-panel key tables.
- Main risk/study areas are lifetime and concurrency: two USB interfaces can share one context, disconnect must coordinate open file descriptors, and both RX URBs reuse the same `usb_rx_buf`, which is worth scrutinizing because interface 0 and 1 callbacks can run concurrently.
