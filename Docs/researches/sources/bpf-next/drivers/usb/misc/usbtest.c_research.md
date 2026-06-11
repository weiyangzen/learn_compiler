# Research: sources/bpf-next/drivers/usb/misc/usbtest.c

Source group: `group-003444-eb5d045544b5`
Grouped report: `Docs/researches/groups/group-003444-eb5d045544b5_research.md`

## `sources/bpf-next/drivers/usb/misc/usbtest.c`
- Purpose: USB core/HCD test driver used through usbfs ioctls to exercise control, bulk, interrupt, isochronous, scatter-gather, halt/unlink, and alignment paths against test-capable devices or generic USB devices.
- Important symbols: `struct usbtest_param_{32,64}` define ioctl ABI; `struct usbtest_dev` caches discovered pipes/endpoints and a scratch buffer; `struct usbtest_info` describes device capabilities; `usbtest_do_ioctl()` dispatches numbered tests 0..29.
- Test infrastructure: `simple_io()` covers synchronous URB loops, `perform_sglist()` covers queued SG I/O, `test_ctrl_queue()` stresses queued control transfers and stall/short-read behavior, `unlink_*` exercises cancellation, `halt_simple()` tests endpoint halt semantics, `test_queue()` drives bulk/iso throughput-style loops.
- Endpoint/config discovery: `get_endpoints()` scans altsettings for bulk/iso/int endpoints, optionally overridden by module parameter `alt`. Generic binding can be enabled with module parameters `vendor` and `product`.
- ABI/integration: the driver exposes `.unlocked_ioctl = usbtest_ioctl` on the USB driver itself rather than a misc/class device; callers use `USBTEST_REQUEST_32` or `USBTEST_REQUEST_64` through usbfs. Timing results are returned in the ioctl struct.
- Dependencies: deep USB core API coverage, including URBs, SG requests, standard control requests, BOS/config descriptor parsing, timers, DMA-coherent buffers, and many endpoint-type helpers.
- Risks: intentionally aggressive test logic can trigger disconnect/suspend corner cases; several tests assume cooperating firmware for data pattern generation or control echo; the file itself notes locking/disconnect caveats around usbfs ioctl handling.
- Study notes: treat this as a USB test harness, not a device driver. The most useful entry points are `usbtest_do_ioctl()`, `simple_io()`, `test_ctrl_queue()`, and `test_queue()` because they define the behavioral coverage matrix.
