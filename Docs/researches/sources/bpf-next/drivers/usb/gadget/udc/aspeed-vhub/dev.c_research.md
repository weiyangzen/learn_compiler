# Research: sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/dev.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/dev.c`
- Purpose: manages each downstream virtual device/port exposed by the vHub, including gadget registration, port enable/disable, standard request handling, and endpoint allocation from the shared pool.
- Important symbols/config: `ast_vhub_dev_enable()/disable()` program per-port registers and interrupt masks; `ast_vhub_std_dev_request()` handles standard USB device/interface/endpoint requests before delegating to the gadget driver; `ast_vhub_udc_match_ep()` assigns unique endpoint numbers from the shared generic endpoint pool.
- Dependencies/integration: integrates with UDC core via `usb_add_gadget_udc()`, `usb_gadget_udc_reset()`, and `usb_gadget_ops`; depends on EP/hub helpers like `ast_vhub_update_epn_stall()`, `ast_vhub_device_connect()`, `ast_vhub_hub_wake_all()`, and `ast_vhub_alloc_epn()`.
- Risks: shared endpoint-pool allocation is custom because IN/OUT address overlap is not supported; device reset/start/stop paths must synchronize software and hardware enable state carefully; optional driver callbacks (`suspend`, `resume`) are invoked with lock dropping.
- Study notes: key conceptual point is that one hardware vHub exports multiple independent gadget UDCs, each backed by a per-port `usb_gadget` and a shared endpoint pool.
