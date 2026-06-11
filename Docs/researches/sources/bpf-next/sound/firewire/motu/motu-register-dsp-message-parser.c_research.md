# Research: sources/bpf-next/sound/firewire/motu/motu-register-dsp-message-parser.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/motu/motu-register-dsp-message-parser.c`
- Purpose: Parses embedded DSP/status messages carried inside isochronous tx packets for register-DSP MOTU devices, maintaining cached meter/parameter state and a small event queue for hwdep consumers.
- Important symbols: `enum register_dsp_msg_type`; `struct msg_parser` with cached `meter`, `param`, and `event_queue`; `snd_motu_register_dsp_message_parser_parse()` walks packet data blocks, decodes message bytes, updates caches, and emits packed 32-bit events via `queue_event()`.
- Dependencies: Packet descriptors from AMDTP receive path, MOTU spec checks for 4pre/AudioExpress byte-layout quirk, FireWire hwdep wait queue, and ALSA UAPI DSP structs.
- Integration role: Streaming-side parser feeding hwdep-visible control/meter snapshots without a separate polling transaction path.
- Risks: Event queue has no overrun check by design; `snd_motu_register_dsp_message_parser_count_event()` reads queue indices without locking; parser state machines (`prev_mixer_src_type`, `prev_msg_type`) assume stable message ordering and may misattribute values if the device reorders messages.
- Study notes: Meter messages intentionally do not update `prev_msg_type` semantics; they can interleave with parameter messages and are treated as non-cacheable sequencing markers.
