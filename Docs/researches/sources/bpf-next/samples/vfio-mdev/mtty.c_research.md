# Research: sources/bpf-next/samples/vfio-mdev/mtty.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/vfio-mdev/mtty.c`
- Purpose: richer sample VFIO mediated PCI serial device emulating one or two 16550-like UART ports over PCI I/O BARs, plus VFIO migration and IRQ plumbing.
- Important symbols: `struct serial_port` models UART registers/FIFO state; `struct mdev_state` adds IRQ eventfds, migration state/files, per-region metadata, and two serial ports; `handle_bar_write()/handle_bar_read()` implement UART behavior; `mtty_set_state()` and helpers implement VFIO migration state machine with save/resume anon-inode files.
- Dependencies/integration: built on `vfio`, `mdev`, `eventfd`, `anon_inode`, PCI/UART register definitions, and VFIO migration/logging APIs. `mtty_driver` advertises availability through `get_available`, while `mtty_dev_ops` wires read/write/ioctl/close and emulated iommufd attach/bind hooks.
- Risks/study notes: sample code is stateful and lock-heavy; serial FIFO/interrupt behavior is approximate, not hardware-complete. `mdev_access()` decodes region index from the high bits of VFIO offset via `MTTY_VFIO_PCI_OFFSET_SHIFT`, unlike `mdpy`. Migration support only serializes `struct serial_port` array plus header; dirty logging ops are stubs returning success. Reset is deferred through `deferred_reset` and state mutex interplay, worth tracing carefully.
