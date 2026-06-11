# Research: sources/bpf-next/drivers/mfd/viperboard.c

Source group: `group-002297-196fcff7733e`
Grouped report: `Docs/researches/groups/group-002297-196fcff7733e_research.md`

## `sources/bpf-next/drivers/mfd/viperboard.c`
Purpose: USB MFD core for the Nano River viperboard. It identifies the board, reads firmware version bytes over vendor control transfers, and hotplugs child devices for GPIO, I2C, and ADC.

Important symbols/configuration:
- `vprbrd_table[]` matches USB VID:PID `2058:1005`.
- `vprbrd_devs[]` defines three child MFD cells: `viperboard-gpio`, `viperboard-i2c`, and `viperboard-adc`.
- `vprbrd_probe()` allocates `struct vprbrd`, initializes a mutex, stores USB device/interface state, reads major and minor version via `usb_control_msg()`, logs version/bus/address, then calls `mfd_add_hotplug_devices()`.

Dependencies and integration role:
- Depends on USB core and MFD core, with child feature drivers expected to consume the shared `struct vprbrd` state from the parent device.
- Serves as the transport/control-plane parent for multiple USB-exposed board functions.

Risks:
- `dev_set_drvdata(&vb->pdev.dev, vb)` is suspicious in isolation because `vb->pdev` is not initialized anywhere visible here.
- Version reads tolerate short/failed control messages by simply leaving `version` partially zeroed and continuing.
- On `mfd_add_hotplug_devices()` failure, the driver frees `vb` but does not clear interface data first; disconnect likely never runs in that failed path, but state ownership is delicate.

Study notes:
- This is a minimal USB-backed MFD parent: no explicit PM, no shared transfer helpers yet, just enough board identity and child enumeration.
