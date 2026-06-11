# Research: sources/bpf-next/drivers/media/usb/as102/as10x_handle.h

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as10x_handle.h`
- Purpose: abstract bus-ops contract for AS10x devices.
- Important symbols: `struct as102_priv_ops_t` defines callbacks for firmware upload, raw send/xfer, stream control, reset, memory read/write, and bulk EP2 reads.
- Dependencies/integration: implemented concretely by `as102_usb_drv.c`, consumed by driver/core/firmware/command code.
- Risks/study notes: several ops are optional or unused in visible subset (`send_cmd`, `reset_target`, `read_write`), so capability assumptions must be made carefully.
