# Research: sources/bpf-next/sound/firewire/bebob/bebob_stream.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/bebob/bebob_stream.c`
Purpose: BeBoB stream discovery, clock-source detection, CMP/AMDTP setup, reservation, start/stop, lock notifications, and stream-format parsing.

Important symbols/configuration: `snd_bebob_rate_table`, `snd_bebob_stream_{get,set}_rate()`, `snd_bebob_stream_get_clock_src()`, `parse_stream_formation()`, `snd_bebob_stream_discover()`, `snd_bebob_stream_{reserve,start,stop,destroy}_duplex()`, and stream lock helpers. Dependencies/integration: heavy consumer of BridgeCo AV/C helpers, CMP, AMDTP AM824, and per-model `spec->rate/clock`. Risks/study notes: this file contains most behavioral policy, including bus-reset recovery assumptions, initial DBC quirk handling, channel-position mapping, and start ordering; unsupported stream format entries abort discovery early.
