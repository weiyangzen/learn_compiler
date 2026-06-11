# Research: sources/bpf-next/drivers/mailbox/bcm-flexrm-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/bcm-flexrm-mailbox.c`
- Purpose and key symbols: large Broadcom FlexRM ring-manager mailbox driver where each mailbox channel is a hardware ring. The core is descriptor construction/parsing for multiple message types (`brcm_message` SPU/SBA) using FlexRM BD/completion formats, DMA pools, MSI, and per-ring state in `struct flexrm_ring`.
- Dependencies and integration: depends on the mailbox framework, DMA mapping/pools, MSI allocation, scatterlists, and `linux/mailbox/brcm-message.h`. `flexrm_send_data()` translates messages into ring descriptors, `flexrm_process_completions()` turns completion descriptors back into client callbacks, and DT xlate configures per-ring MSI thresholds/timers.
- Risks and study notes: descriptor accounting is the heart of correctness here: toggle bits, next-table descriptors, request ID bitmap reuse, and DMA map/unmap symmetry are the main review surfaces. Batch messages are supported, but error handling is per-submessage; debugfs exposes useful runtime evidence (`config`, `stats`) for tracing ring exhaustion and completion drift.
