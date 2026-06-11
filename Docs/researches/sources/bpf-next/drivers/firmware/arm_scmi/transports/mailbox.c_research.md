# Research: sources/bpf-next/drivers/firmware/arm_scmi/transports/mailbox.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/mailbox.c`
- Purpose: mailbox-based SCMI transport using shared memory plus one to four mailbox channels depending on DT topology.
- Important symbols: `struct scmi_mailbox`, `mailbox_chan_validate()`, `mailbox_chan_setup()`, `tx_prepare()`, `rx_callback()`, `mailbox_send_message()`, `mailbox_mark_txdone()`, `mailbox_clear_channel()`, and `scmi_mailbox_desc`.
- Dependencies/integration/risk/study notes: depends on mailbox framework, `common.h`, and shmem ops from the transport core. Integration is highly DT-shape-sensitive (`mboxes`/`shmem` counts determine uni/bidir channel roles). Key risk is queue semantics: the driver serializes TX with `chan_lock` to prevent mailbox-layer queueing from distorting SCMI per-message timeouts.
