# Research: sources/bpf-next/sound/firewire/tascam/tascam.h

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/tascam/tascam.h`
- Purpose: Shared declarations for the TASCAM FireWire driver.
- Important symbols: `struct snd_tscm_spec`, `struct snd_fw_async_midi_port`, `struct snd_tscm`, register-offset constants, `enum snd_tscm_clock`, and public APIs for stream/transaction/proc/PCM/MIDI/hwdep creation.
- Dependencies: ALSA, FireWire, AMDTP, ISO resources, UAPI structs for TASCAM hwdep events.
- Integration role: Internal ABI tying together transport, frontend, and async MIDI code.
- Risks: Queue sizes and MIDI port maxima are fixed compile-time caps; async MIDI helpers rely on callers honoring lifecycle ordering (`run`/`finish`).
- Study notes: The header documents unsupported FE-8 control messaging registers, giving useful context for why the driver stops at FW-1884/1082/1804.
