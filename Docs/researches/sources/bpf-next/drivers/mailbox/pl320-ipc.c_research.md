# Research: sources/bpf-next/drivers/mailbox/pl320-ipc.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/pl320-ipc.c`
- Purpose: ARM PL320 IPC support implemented as a standalone AMBA driver with exported synchronous transmit and notifier-based receive APIs, not via the generic mailbox framework.
- Important symbols/config: global state includes `ipc_base`, one IRQ, a mutex for TX mailbox 1, a completion for blocking transmit, and an atomic notifier chain for RX mailbox 2.
- Core flow: `pl320_ipc_transmit()` serializes callers, writes seven data registers plus SEND, waits up to 1 second for IRQ completion, then reads back the response; IRQ handler completes TX requests for mailbox 1 and dispatches RX mailbox 2 messages through `atomic_notifier_call_chain(data[0], data + 1)`.
- Dependencies/integration: AMBA probe manually `ioremap()`s the resource, configures mailbox sources/destinations/masks, and exports three symbols: transmit, notifier register, notifier unregister.
- Risks/study notes: no remove path or managed cleanup is visible here; the API is process-global and singleton, so only one PL320 instance is realistically supported by this code.
