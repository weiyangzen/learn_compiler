# Research: sources/bpf-next/drivers/hid/hid-hyperv.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-hyperv.c`
Purpose: Hyper-V synthetic HID transport, bridging VMBus input protocol into a dynamically created HID device.

- Important symbols/config: synthetic protocol structs (`synthhid_*`, `pipe_prt_msg`), `struct mousevsc_dev` for VMBus/HID bridge state, `mousevsc_ll_driver` providing custom parse/raw hooks to HID core.
- Dependencies: Hyper-V VMBus APIs, HID low-level driver API, completion/wakeup handling.
- Integration role: `mousevsc_probe()` opens the VMBus channel, negotiates protocol/device info, allocates a HID device, injects the host-provided report descriptor, and registers it. `mousevsc_on_receive()` handles protocol response, initial descriptor blob, and input reports from the host. Separate `mousevsc_hid_driver` binds the synthetic HID device created with vendor/product `0x045E:0x0621`.
- Risks: protocol parsing trusts host data except for limited bounds checks; `mousevsc_hid_raw_request()` is a stub returning 0; resume reconnects VSP but visible code does not rebuild or revalidate report descriptors beyond reconnect; the SA-167 workaround mutates a descriptor byte by absolute offset.
- Study notes: this is another transport-emulation driver like Goodix, but over VMBus instead of SPI. Follow channel callback -> protocol handshake -> `hid_add_device()`.
