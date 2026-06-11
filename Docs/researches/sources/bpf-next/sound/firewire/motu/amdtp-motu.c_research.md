# Research: sources/bpf-next/sound/firewire/motu/amdtp-motu.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/motu/amdtp-motu.c`
- Purpose: MOTU-specific AMDTP packetizer/parser handling PCM, embedded MIDI, SPH timing cache, optional DSP message extraction, and tracepoints.
- Important symbols/configuration: `struct amdtp_motu` tracks PCM chunk layout, MIDI offsets/ports, per-port pacing interval, and a shared `amdtp_motu_cache`. `amdtp_motu_set_parameters()` computes `data_block_quadlets` from device packet format metadata. MIDI pacing uses `MIDI_BYTES_PER_SECOND 3093`.
- Dependencies/integration: Builds on generic `amdtp_stream_*()` and uses `snd_motu_*_dsp_message_parser_parse()` depending on device flags. SPH timestamps are cached from RX and rewritten on TX to preserve event timing.
- Risks: The packet format is dense and byte-offset driven; wrong `snd_motu_packet_format` metadata would corrupt PCM/MIDI parsing. Timing cache head/tail logic assumes producer/consumer cadence across duplex domains stays aligned.
- Study notes: This is the key MOTU transport file; the SPH cache mechanism is the distinctive behavior to understand first.
