# Research: sources/bpf-next/drivers/usb/dwc3/gadget.c

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/dwc3/gadget.c`
- Purpose: main DWC3 peripheral-mode implementation. It owns endpoint enable/disable, request queueing, TRB ring setup/reclaim, EP0/control-flow coordination, gadget start/stop, soft connect/disconnect, link-state handling, remote wakeup, and IRQ/event processing.
- Important symbols/configuration: `dwc3_send_gadget_ep_cmd()`, `__dwc3_gadget_ep_enable()`, `dwc3_prepare_*trb*()`, `__dwc3_gadget_kick_transfer()`, `dwc3_stop_active_transfer()`, `dwc3_gadget_run_stop()`, `dwc3_gadget_init()/exit()`. Many behaviors are revision-gated with `DWC3_VER_IS_*`, speed-gated, or conditioned on FIFO resize / stream / MST / LPM quirks.
- Dependencies: Linux USB gadget core, DMA mapping/coherent allocators, runtime PM, threaded IRQs, `core.h` register/structure definitions, `io.h` MMIO helpers, `gadget.h` inline helpers, and tracepoints from `trace.h`.
- Integration role: this is the DWC3 gadget backend registered through `usb_gadget_ops` and `usb_ep_ops`; glue/core code enters here via `dwc3_gadget_init()`, runtime suspend/resume helpers, and IRQ delivery.
- Risks: high race surface around `ENDTRANSFER`, EP0 state transitions, delayed stop/start flags, request giveback while dropping the controller spinlock, and TRB enqueue/dequeue accounting. The file also embeds many silicon-version workarounds; changing one path can regress only specific IP revisions or speeds.
- Study notes: follow the lifecycle in this order: gadget init -> endpoint init -> queue path -> TRB prep -> event reclaim -> disconnect/reset. The most nontrivial subsystems are isochronous scheduling, stream handling, FIFO resizing, and event-buffer masking/unmasking.
