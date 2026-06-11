# Research: sources/bpf-next/drivers/mailbox/bcm74110-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/bcm74110-mailbox.c`
- Purpose and key symbols: Broadcom BCM74110 mailbox with a higher-level framed protocol packed into one 32-bit header (`BCM_MSG_*` bitfields). It supports service-oriented channels (`INIT`, `PMC`, `SCMI`, `DPFE`), link training, and shared-memory handshake setup before normal use.
- Dependencies and integration: registers one mailbox channel per service ID, uses a receive IRQ plus an internal linked-list queue for deferred `INIT` responses, and drives startup sequencing in probe via `bcm74110_mbox_init()`, `bcm74110_mbox_link_training()`, and shared-memory init messages.
- Risks and study notes: the initialization protocol is stateful and synchronous, implemented with polling sleeps and list-based matching on `FUNC`; that path is the main fragility. Non-INIT service callbacks only signal “message available” via `mbox_chan_received_data(chan, NULL)`, so consumers must know shared-memory conventions elsewhere.
