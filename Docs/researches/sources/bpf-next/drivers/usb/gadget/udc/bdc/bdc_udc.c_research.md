# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_udc.c

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_udc.c`
- Purpose: gadget-facing UDC glue for BDC: interrupt dispatch, connect/disconnect handling, pullup/wakeup/self-powered operations, ep0 bring-up on connect, and registration with the Linux UDC framework.
- Important symbols: upstream-port handlers `bdc_sr_uspc`, `bdc_uspc_connected/disconnected`; threaded IRQ flow `bdc_udc_interrupt`; gadget ops `bdc_udc_start/stop/pullup/set_selfpowered/wakeup`; init/exit `bdc_udc_init/exit`.
- Dependencies: endpoint layer, command layer, delayed work for function-wake notifications, Linux gadget core.
- Integration role: completes the controller stack by registering the gadget, enabling ep0 early, reacting to status reports, and bridging port/link events to gadget-driver callbacks like `disconnect`, `suspend`, `resume`, and `usb_gadget_udc_reset`.
- Risks: connect/disconnect and remote-wakeup flows are stateful and timing-sensitive; ep0 is configured only after speed is known from connect status; `bdc_udc_interrupt()` may trigger `bdc_reinit()` after consuming status reports, so post-disconnect recovery depends on correct flagging.
- Study notes: this file is where hardware “port events” become Linux gadget lifecycle events. The delayed function-wake notification logic is USB3-specific and easy to miss.
