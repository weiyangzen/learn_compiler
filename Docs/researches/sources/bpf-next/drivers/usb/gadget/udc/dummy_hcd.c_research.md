# Research: sources/bpf-next/drivers/usb/gadget/udc/dummy_hcd.c

Source group: `group-003424-2f4d927ac952`
Grouped report: `Docs/researches/groups/group-003424-2f4d927ac952_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/dummy_hcd.c`
- Purpose: in-kernel USB host+gadget emulator. It simulates both a UDC and an HCD so gadget drivers and host drivers can talk without real hardware.
- Important symbols: module params `is_super_speed`, `is_high_speed`, `num`; gadget-side structs `dummy_ep`, `dummy_request`, `dummy`; host-side structs `dummy_hcd`, `urbp`; gadget ops `dummy_ops`, endpoint ops `dummy_ep_ops`, host controller `dummy_hcd`; core engines `dummy_queue()`, `dummy_timer()`, `transfer()`, `dummy_hub_control()`, `dummy_udc_probe()`, `dummy_hcd_probe()`.
- Dependencies: gadget core, HCD framework, platform devices, hrtimers, scatter-gather iterators, USB descriptor helpers, and the generic UDC core.
- Integration role: testing harness and behavioral reference. It exercises UDC core registration, async callback suppression, reset/suspend/resume paths, endpoint matching, request giveback, and root-hub control logic in one self-contained module.
- Risks: the emulation is intentionally approximate. Isochronous transfers are declared unsupported even though some validation/hub paths mention them. Timing and bandwidth are synthetic. There are at least two visible code concerns: `dummy_start_ss()` has dead code after `return 0`, so the `urbs` sysfs file is never created there; stream bookkeeping also looks suspect because helpers like `get_max_streams_for_pipe()` expect a pipe value but some callers pass an endpoint number, which can collapse indexing/direction handling.
- Study notes: read this file as two linked halves. Gadget requests queue on `dummy_ep::queue`; host URBs queue on `dummy_hcd::urbp_list`; `dummy_timer()` advances both sides and enforces simplified USB packet semantics.
