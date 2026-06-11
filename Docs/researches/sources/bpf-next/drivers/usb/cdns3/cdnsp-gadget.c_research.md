# Research: sources/bpf-next/drivers/usb/cdns3/cdnsp-gadget.c

Source group: `group-003399-aed1088a57a0`
Grouped report: `Docs/researches/groups/group-003399-aed1088a57a0_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-gadget.c`
- Purpose: main gadget-side controller runtime: controller start/stop/reset, endpoint enable/disable, request queue/dequeue, slot/device setup, wakeup/pullup, and UDC registration lifecycle.
- Important symbols/config: controller lifecycle (`cdnsp_halt()`, `cdnsp_reset()`, `cdnsp_start()`, `cdnsp_run()`, `cdnsp_stop()`), endpoint ops (`cdnsp_gadget_ep_enable/disable/queue/dequeue/set_halt/set_wedge`), command completion wait (`cdnsp_wait_for_cmd_compl()`), device management (`cdnsp_enable_slot()`, `cdnsp_disable_slot()`, `cdnsp_setup_device()`, `cdnsp_reset_device()`), and gadget registration (`cdnsp_gadget_init()` via role driver setup).
- Dependencies: Linux gadget core, DMA mapping, MMIO poll helpers, Cadence DRD/core glue (`core.h`, `drd.h`, `gadget-export.h`), memory/ring helpers from other `cdnsp-*` units, and many register/TRB macros from `cdnsp-gadget.h`.
- Integration role: central bridge between Linux UDC/gadget APIs and the hardware-facing ring/command machinery. It owns `usb_ep_ops`, `usb_gadget_ops`, startup sequencing, and port/slot policy.
- Risks: heavy reliance on controller state bits and command/event ordering. `cdnsp_wait_for_cmd_compl()` scans the event ring manually and can fail if completion ordering assumptions break. Endpoint disable path stops endpoints, drains pending requests, invalidates queued events, and reconfigures contexts; any mismatch there risks stuck rings or stale completions. Hardware-specific “chicken bits” and APB timeout overrides are platform-sensitive.
- Study notes: useful top-down reading order is `__cdnsp_gadget_init()` -> `cdnsp_gen_setup()` -> `cdnsp_mem_init()` -> endpoint init -> `cdnsp_run()`. For runtime I/O flow, follow `usb_ep_ops.queue` into `cdnsp_ep_enqueue()` and then into ring queuing in `cdnsp-ring.c`.
