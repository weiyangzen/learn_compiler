# Research: sources/bpf-next/sound/firewire/tascam/tascam-stream.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/tascam/tascam-stream.c`
- Purpose: TASCAM session/stream backend: clock read/write, channel enablement, register-based session start/stop, iso resource allocation, and AMDTP domain control.
- Important symbols: `get_clock()` polls clock-status register with retries; `set_clock()` encodes base rate/multiplier and writes multiplex mode; `enable_data_channels()`, `set_stream_formats()`, `begin_session()`, `finish_session()` program device registers; `snd_tscm_stream_reserve_duplex()` and `...start_duplex()` handle reconfiguration and long TX init skip after rate changes.
- Dependencies: Raw `snd_fw_transaction()`, `fw_iso_resources`, AMDTP TASCAM helpers, and model spec channel counts.
- Integration role: Central shared transport backend for TASCAM PCM/MIDI/hwdep paths.
- Risks: Several register writes are marked “unknown purpose” or “little conviction”; session sequencing is device-specific and fragile; update/reset path only aborts PCM streams and depends on later re-registration.
- Study notes: RX stream always reserves at `SCODE_400`, while TX uses device max speed, an observed hardware asymmetry.
