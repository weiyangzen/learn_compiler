# Research: sources/bpf-next/tools/usb/ffs-aio-example/multibuff/host_app/test.c

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/usb/ffs-aio-example/multibuff/host_app/test.c`
- Purpose: libusb host-side companion for the multibuffer FunctionFS example, repeatedly reading bulk data from the gadget.
- Important symbols/config: `struct test_state` holds libusb context/device/handle and whether a kernel driver was detached; `test_init()` finds vendor/product `0x1d6b:0x0105`, opens it, detaches and reclaims interface 0 if needed; `main()` reads endpoint descriptors from config 0 and loops on `libusb_bulk_transfer()`.
- Dependencies/integration: depends on libusb device enumeration and on the gadget exposing the expected VID/PID and interface layout from the paired device app.
- Risks/study notes: `test_exit()` is unreachable because `main()` loops forever; `libusb_config_descriptor` is not freed; only the first endpoint address is used, matching the device app’s write-only behavior.
