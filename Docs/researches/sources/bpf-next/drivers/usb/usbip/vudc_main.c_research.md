# Research: sources/bpf-next/drivers/usb/usbip/vudc_main.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/usb/usbip/vudc_main.c`
Module entry/exit for the virtual USB device controller: exposes `num` as `module_param_named`, registers `vudc_driver`, allocates `vudc_device` instances with `alloc_vudc_device()`, and tracks them in `vudc_devices`. Integration is platform-driver based via `vudc_probe`/`vudc_remove` and sysfs groups `vudc_groups`; failure handling unregisters all already-added devices. Risk points are the all-or-nothing init path and the implicit probe-success test `platform_get_drvdata(udc_dev->pdev)`.
