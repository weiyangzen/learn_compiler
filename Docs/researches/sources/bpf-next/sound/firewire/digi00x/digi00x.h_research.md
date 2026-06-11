# Research: sources/bpf-next/sound/firewire/digi00x/digi00x.h

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/digi00x/digi00x.h`
- Purpose: Shared ABI/internal header for the Digi driver family subset shown here.
- Important symbols/configuration: `struct snd_dg00x` aggregates ALSA card, FireWire unit, duplex AMDTP streams/resources, stream counters, hwdep lock state, async message handler, console flag, and `amdtp_domain`. Register offsets under `DG00X_ADDR_BASE` define the device control map.
- Dependencies/integration: Pulls in ALSA core/PCM/rawmidi/hwdep headers plus shared FireWire helpers `lib.h`, `iso-resources.h`, and `amdtp-stream.h`. Declares `amdtp_dot_*()` hooks implemented elsewhere.
- Risks: Several offsets are documented as unknown or partially known; register-level code elsewhere relies on these magic values.
- Study notes: Enumerations are compact and reused for proc/PCM rule logic, so invalid hardware register values need guarding in callers.
