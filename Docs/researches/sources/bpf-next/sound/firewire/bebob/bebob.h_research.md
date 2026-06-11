# Research: sources/bpf-next/sound/firewire/bebob/bebob.h

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/bebob/bebob.h`
Purpose: shared BeBoB driver interface and state definition.

Important symbols/configuration: `struct snd_bebob`, `snd_bebob_spec` with `clock/rate/meter` hooks, stream formation tables, quirk bits, inline register reads, AV/C/BridgeCo helper declarations, and model-specific spec externs. Dependencies/integration: bridges ALSA core, FireWire core, AMDTP AM824 streaming, CMP, FCP, iso resources, and per-model helpers. Risks/study notes: `snd_bebob` is the central ownership object; many later files rely on `spec` indirection and on `tx_stream_formations/rx_stream_formations` being discovered correctly.
