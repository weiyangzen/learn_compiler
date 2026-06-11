# Research: sources/bpf-next/drivers/net/can/usb/kvaser_usb/kvaser_usb_devlink.c

Source group: `group-002362-6373b3e46757`
Grouped report: `Docs/researches/groups/group-002362-6373b3e46757_research.md`

## `sources/bpf-next/drivers/net/can/usb/kvaser_usb/kvaser_usb_devlink.c`
- Purpose: exposes Kvaser device metadata and per-port registration through devlink.
- Important symbols: `kvaser_usb_devlink_info_get()` publishes serial number, firmware version, board revision, and board ID (EAN) if available; `kvaser_usb_devlink_port_register()` binds each CAN netdev to a physical devlink port.
- Integration role: used by core probe/remove and per-channel init/remove; `kvaser_usb_devlink_ops` is passed to `devlink_alloc()` in the core.
- ABI/config relevance: formats EAN and version fields into devlink generic keys rather than inventing vendor-specific attributes.
- Risks/study notes: info exposure depends on backend population of `serial_number`, `fw_version`, `hw_revision`, and `ean[]`; missing or partially initialized values simply suppress fields.
