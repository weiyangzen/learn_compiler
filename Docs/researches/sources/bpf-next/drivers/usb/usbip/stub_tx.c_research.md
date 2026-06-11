# Research: sources/bpf-next/drivers/usb/usbip/stub_tx.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/stub_tx.c`
- Purpose: server-side transmit/completion path, converting completed local URBs and unlink completions back into USB/IP reply PDUs.
- Important symbols: `stub_complete()` completion handler, `stub_send_ret_submit()`, `stub_send_ret_unlink()`, `stub_enqueue_ret_unlink()`.
- Dependencies: kernel socket sendmsg, scatter-gather helpers, `usbip_alloc_iso_desc_pdu()`, stub list queues.
- Integration role: completed URBs move from `priv_init` to `priv_tx`; TX thread serializes headers, payload, and iso descriptors, sends them over TCP, then frees URB-private state.
- Risks: split-SG reassembly and isochronous packing are sensitive to length/accounting correctness; completion path deliberately ignores closed connections until cleanup; malloc/send failures escalate to USB/IP event-handler shutdown.
- Study notes: unlink replies are logically separate PDUs and are sent after submit replies, matching the race-handling comment in `stub_tx_loop()`.
