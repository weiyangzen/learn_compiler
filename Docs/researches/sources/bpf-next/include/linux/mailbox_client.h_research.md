# Research: sources/bpf-next/include/linux/mailbox_client.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mailbox_client.h`
Defines the public mailbox client-side contract: `struct mbox_client` and the exported APIs for binding, requesting channels, sending, flushing, peeking, txdone signaling, and freeing channels. Important behavioral knobs are `tx_block`, `tx_tout`, `knows_txdone`, plus the three atomic callbacks `rx_callback`, `tx_prepare`, and `tx_done`.
This header depends on the device model and OF support, and it integrates with controller-side abstractions from `mailbox_controller.h`. Study notes: the API surface is intentionally small, but concurrency semantics matter a lot because several callbacks are documented as atomic and controller/client must agree on who drives transmit completion.
