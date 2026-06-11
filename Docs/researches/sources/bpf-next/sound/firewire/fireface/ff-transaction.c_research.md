# Research: sources/bpf-next/sound/firewire/fireface/ff-transaction.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireface/ff-transaction.c`
- Purpose: Async transaction and workqueue infrastructure for Fireface MIDI TX/RX and unsolicited device messages.
- Important symbols/configuration: `transmit_midi_msg()` enforces inter-message pacing via `next_ktime[port]` based on MIDI baud rate. `snd_ff_transaction_register()` allocates a suitable local address handler whose low 32 bits must be zero.
- Dependencies/integration: Outbound MIDI uses protocol `fill_midi_msg()` and `fw_send_request()`. Inbound async writes are acknowledged in `handle_msg()` and passed to protocol `handle_msg()`. Driver `update` must call `snd_ff_transaction_reregister()`.
- Risks: Allocation retries across many top-level address prefixes until a hardware-compatible offset is found. If a protocol-specific write address is misconfigured by userspace, inbound message handling may silently stop.
- Study notes: This is an async, callback-based path unlike Digi’s simpler synchronous register accesses.
