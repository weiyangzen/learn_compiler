# Research: sources/bpf-next/sound/firewire/amdtp-am824.h

Source group: `group-004214-4c7f90a8a739`
Grouped report: `Docs/researches/groups/group-004214-4c7f90a8a739_research.md`

## `sources/bpf-next/sound/firewire/amdtp-am824.h`
- Purpose: public interface for the AM824 helper layer.
- Important symbols: format bit macros `AM824_IN_PCM_FORMAT_BITS` / `AM824_OUT_PCM_FORMAT_BITS`, channel limits `AM824_MAX_CHANNELS_FOR_PCM` and `AM824_MAX_CHANNELS_FOR_MIDI`, and the exported AM824 setup/position/trigger/init functions.
- Dependencies/integration: included by FireWire device-family drivers that need AM824-based PCM/MIDI transport on top of `amdtp-stream.h`.
- Risks/study notes: the header makes the design limits explicit; the implementation only supports one MIDI-conformant data channel, so multi-channel MIDI packaging would require interface and data-structure changes.
