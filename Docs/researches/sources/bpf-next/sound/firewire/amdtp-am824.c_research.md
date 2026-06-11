# Research: sources/bpf-next/sound/firewire/amdtp-am824.c

Source group: `group-004214-4c7f90a8a739`
Grouped report: `Docs/researches/groups/group-004214-4c7f90a8a739_research.md`

## `sources/bpf-next/sound/firewire/amdtp-am824.c`
- Purpose: AM824 protocol adapter on top of the generic AMDTP stream layer, packing/unpacking PCM and MIDI into IEC 61883-6 data blocks.
- Important symbols: `struct amdtp_am824`, `amdtp_am824_set_parameters()`, PCM serializers (`write_pcm_s32()`, `read_pcm_s32()`, `write_pcm_silence()`), MIDI handlers (`write_midi_messages()`, `read_midi_messages()`), and `amdtp_am824_init()`.
- Dependencies/integration: depends on `amdtp_stream_*()` services, ALSA PCM/rawmidi substreams, `amdtp_rate_table`, and stream direction callbacks to process IR/IT payloads.
- Risks/study notes: MIDI support is capped at one AM824 MIDI channel / eight ports; only the first `MAX_MIDI_RX_BLOCKS` data blocks are considered for outgoing MIDI bytes due to device quirks; FIFO-based MIDI rate limiting is heuristic, not hardware-discovered.
