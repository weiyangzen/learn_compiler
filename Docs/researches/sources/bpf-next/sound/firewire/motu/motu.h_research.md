# Research: sources/bpf-next/sound/firewire/motu/motu.h

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/motu/motu.h`
- Purpose: Shared interface and data model for MOTU driver modules.
- Important symbols: `struct snd_motu_packet_format`, `struct amdtp_motu_cache`, `struct snd_motu`, `enum snd_motu_spec_flags`, `enum snd_motu_clock_source`, `enum snd_motu_protocol_version`, `struct snd_motu_spec`; inline protocol dispatchers select v1/v2/v3 implementation by `spec->protocol_version`.
- Dependencies: ALSA core types, FireWire types, internal `lib.h`, `amdtp-stream.h`, `iso-resources.h`.
- Integration role: ABI between MOTU compilation units; spec flags determine MIDI slot layout and DSP parser class.
- Risks: Extensive reliance on spec pointer equality in .c files means spec objects are effectively part of runtime ABI; `message_parser` is typeless `void *`, so parser selection must stay consistent with spec flags.
- Study notes: Packet formats carry byte offsets for MIDI and PCM plus per-rate-mode chunk counts; that structure is the bridge between protocol discovery and AMDTP packetization.
