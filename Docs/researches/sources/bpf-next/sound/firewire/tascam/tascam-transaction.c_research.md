# Research: sources/bpf-next/sound/firewire/tascam/tascam-transaction.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/tascam/tascam-transaction.c`
- Purpose: Handles TASCAM async MIDI receive registration plus async MIDI transmit packetization and scheduling.
- Important symbols: `calculate_message_bytes()` classifies MIDI status bytes; `fill_message()` packs ALSA rawmidi bytes into 4-byte FireWire quadlets with labels and running-status/SysEx handling; `midi_port_work()` schedules timed outgoing transactions; `handle_midi_tx()` decodes incoming quadlets from the device; `snd_tscm_transaction_register/reregister/unregister()` manage handler address and device LED/messaging registers.
- Dependencies: FireWire async request APIs, workqueues, rawmidi transmit/receive helpers, TASCAM register offsets.
- Integration role: Async control-plane companion to streaming transport, enabling separate MIDI ingress/egress.
- Risks: MIDI framing/state machine is intricate; SysEx handling returns `0` in some partial cases to reschedule later; unregister path writes zeroed registers without checking errors.
- Study notes: Outgoing timing is rate-limited to MIDI baud (`31250`) using `next_ktime`, not just workqueue throughput.
