# Research: sources/bpf-next/drivers/usb/gadget/udc/pxa27x_udc.c

Source group: `group-003428-dd65599b731b`
Grouped report: `Docs/researches/groups/group-003428-dd65599b731b_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/pxa27x_udc.c`
- Purpose: PXA27x full-speed gadget UDC driver with PIO-only data movement, fixed predeclared endpoint mappings, debugfs support, and optional PHY/GPIO-based VBUS/pullup integration.
- Important symbols/configuration: singleton `memory`/`the_controller`; endpoint matching helpers `is_match_usb_pxa()`, `find_pxa_ep()`, `update_pxa_ep_matches()`; endpoint queue/completion helpers `ep_add_request()`, `req_done()`, `handle_ep()`; ep0 state machine functions `handle_ep0_ctrl_req()` and `handle_ep0()`; enable/disable path `udc_enable()`/`udc_disable()`.
- Dependencies: platform driver APIs, clock API, GPIO descriptor API or legacy machine callback, USB PHY notifier interface, USB gadget core, debugfs, and definitions/macros from `pxa27x_udc.h`.
- Integration role: exposes a small logical USB endpoint set (`udc_usb_ep[]`) to gadget drivers while mapping them onto a larger statically preconfigured set of physical PXA endpoints (`pxa_ep[]`) keyed by configuration/interface/altsetting. It handles hardware reconfiguration IRQs by synthesizing gadget `SET_CONFIGURATION` / `SET_INTERFACE` callbacks instead of relying on gadget-layer reprovisioning.
- Design characteristics: unlike the 25x driver, endpoint matching is dynamic at runtime but only within a precomputed table. `should_enable_udc()`/`should_disable_udc()` combine pullup, bound-driver, and VBUS/PHY state before touching hardware. Requests may be serviced immediately from `pxa_ep_queue()` or continued from IRQ context.
- Risks: the file itself admits multiple-interface handling is dubious because hardware exposes only one “active interface/altsetting” view; the static endpoint table is a workaround, not a general solution. `handle_ep0()` intentionally avoids some packet-complete acknowledgments due to hardware bugs, so ep0 behavior is subtle and timing-sensitive. `pxa_ep_disable()` returns `-EINVAL` when the queue is non-empty and therefore does not itself drain requests, which differs from many UDC drivers and matters during teardown sequencing.
- Study notes: start with the static endpoint tables in `memory`, then read `find_pxa_ep()` and `pxa27x_change_configuration()/pxa27x_change_interface()` to understand the driver’s core abstraction. After that, inspect `handle_ep0()` and `irq_handle_data()` for transfer mechanics and IRQ demultiplexing.
