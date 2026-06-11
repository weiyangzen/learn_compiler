# Research: sources/bpf-next/drivers/uio/uio_hv_generic.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/uio/uio_hv_generic.c`
- Purpose: generic Hyper-V VMBus UIO driver exposing ring buffers, interrupt/monitor pages, and optional send/receive GPADL buffers to userspace.
- Important symbols/config: `struct hv_uio_private_data`; mappings `TXRX_RING_MAP`, `INT_PAGE_MAP`, `MON_PAGE_MAP`, `RECV_BUF_MAP`, `SEND_BUF_MAP`; callbacks `hv_uio_irqcontrol()`, `hv_uio_channel_cb()`, `hv_uio_rescind()`, `hv_uio_new_channel()`.
- Dependencies: Hyper-V VMBus internals, UIO core, vmalloc/GPADL setup, sysfs ring helpers from the Hyper-V bus code.
- Integration role: userspace can bind arbitrary VMBus devices and directly interact with channels and shared buffers; primary channel is opened on first UIO open and closed on last release.
- Risks: very high userspace trust model; rescind handling changes device lifetime and sets `info.irq = 0` so reads fail with `-EIO`; networking devices allocate large buffers and establish GPADLs, so failure handling matters.
- Study notes: this is a richer UIO transport adapter rather than a simple BAR exporter; study open/close, rescind, and ring mmap preparation.
