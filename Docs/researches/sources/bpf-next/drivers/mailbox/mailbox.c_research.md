# Research: sources/bpf-next/drivers/mailbox/mailbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/mailbox.c`
- Purpose: generic Linux mailbox core shared by all controller drivers and clients in this subset.
- Important symbols/config: maintains global controller list `mbox_cons`; each `mbox_chan` has a fixed-length TX ring (`msg_data`, `msg_free`, `msg_count`), `active_req`, completion for blocking sends, and `txdone_method` selected as IRQ, polling, or client ACK.
- Core flow: `mbox_send_message()` enqueues a pointer, `msg_submit()` calls optional client `tx_prepare()` then controller `send_data()`, and completion advances via `mbox_chan_txdone()`, `mbox_client_txdone()`, polling `last_tx_done()`, or controller `flush()`. `tx_tick()` clears `active_req`, submits the next queued message, invokes client `tx_done()`, and completes blocking waits.
- Dependencies/integration: `mbox_request_channel()` resolves `mboxes` references through fwnode/OF translators, binds an `mbox_client`, calls controller `.startup()`, and increments the controller module refcount; `mbox_controller_register()` initializes channel locks/timers and provides default index-based FW translation when none is supplied.
- Risks/study notes: the core never copies client messages, it only queues pointers, so payload storage must outlive transmission until `tx_done()`; `mbox_free_channel()` drops queued messages silently; poll-based controllers must supply `last_tx_done`; client ACK mode is auto-selected when the controller is poll-based and the client advertises `knows_txdone`.
