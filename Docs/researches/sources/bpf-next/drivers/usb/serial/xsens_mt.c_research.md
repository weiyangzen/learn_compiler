# Research: sources/bpf-next/drivers/usb/serial/xsens_mt.c

Source group: `group-003458-1917c346f7ea`
Grouped report: `Docs/researches/groups/group-003458-1917c346f7ea_research.md`

## `sources/bpf-next/drivers/usb/serial/xsens_mt.c`
- Purpose: minimal binding driver for Xsens motion tracker USB interfaces that should appear as a single serial port only on interface 1.
- Important symbols: `xsens_mt_probe()` accepts only `bInterfaceNumber == 1`; the driver otherwise just publishes a one-port `usb_serial_driver`.
- Dependencies: usb-serial core and static VID/PID matching for several MTi models.
- Integration role: effectively acts as a filter so the usb-serial subsystem binds only to the intended interface of composite Xsens devices.
- Risks: there is no device-specific open/configuration logic, so all behavior depends on generic usb-serial handling and interface numbering staying stable across firmware variants.
- Study notes: simple probe gating is the entire specialization here.
