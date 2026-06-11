# Research: sources/bpf-next/drivers/input/serio/hyperv-keyboard.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/hyperv-keyboard.c`
Purpose: Hyper-V synthetic keyboard frontend that translates VMBus keyboard packets into serio scancodes.  
Important symbols/configuration: protocol structs for request/response/events; `hv_kbd_dev` with `started` gate and completion-based version negotiation; `hv_kbd_on_receive()` maps `IS_E0`, `IS_E1`, and `IS_BREAK` into XT set 1 style bytes.  
Dependencies/integration: depends on VMBus/Hyper-V core (`vmbus_open`, `vmbus_sendpacket`, `foreach_vmbus_pkt`) and exposes a `SERIO_8042_XL` port to normal keyboard stack.  
Risks/study notes: receive path trusts host framing after minimal validation; `started` is protected by spinlock and silently drops events before serio start; suspend/resume reopens the channel and renegotiates protocol, so handshake failures are the main lifecycle risk.
