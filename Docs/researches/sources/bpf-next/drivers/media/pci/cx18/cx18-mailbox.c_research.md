# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-mailbox.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-mailbox.c`
- Purpose: implements bidirectional mailbox protocol with the CX23418 firmware, including synchronous host-to-firmware API calls, IRQ-time intake of firmware-to-host commands, and workqueue-based completion handling.
- Important pieces: `api_info[]` maps command IDs to target processor and timeout behavior; `cx18_api_call()` serializes mailbox use, writes commands/args, triggers SW1 interrupts, waits for ack, and returns firmware error state; `cx18_api_epu_cmd_irq()` snapshots incoming CPU/APU mailboxes in IRQ context and schedules work orders when needed.
- Data-path integration: `epu_dma_done()` turns firmware MDL-ack notifications into stream queue transitions and dispatches data to DVB, ALSA, VB2, or normal read queues; `cx18_api_func()` adapts cx2341x encoder-control commands into mailbox calls.
- Dependencies: requires SCB layout, IRQ primitives, stream/queue helpers, ALSA callback hooks, and extensive driver state from `struct cx18`.
- Risks/study notes: stale mailbox handling is a first-class concern and the code contains explicit mitigation for self-acked or half-updated mailboxes; timeout tuning is command-specific (`API_FAST`, `API_SLOW`); mailbox correctness is central to all capture and firmware interaction.
