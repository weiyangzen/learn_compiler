# Research: sources/bpf-next/sound/firewire/fireworks/fireworks.h

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireworks/fireworks.h`
- Purpose: Internal shared definitions for the Fireworks driver.
- Important symbols/configuration: `struct snd_efw` holds transaction sequence state, quirks, PCM/MIDI capabilities, duplex streams plus CMP connections, meter topology, hwdep event queue, and response ring buffer pointers. `struct snd_efw_hwinfo` describes the firmware capability block layout.
- Dependencies/integration: Includes shared helpers `packets-buffer.h`, `iso-resources.h`, `amdtp-am824.h`, `cmp.h`, `lib.h`; declares command, transaction, stream, proc, MIDI/PCM, and hwdep interfaces.
- Risks: Packed firmware data structures and many device-specific enums mean endian/size correctness matters. Response buffer fields are manipulated concurrently under spinlock in transaction/hwdep paths.
- Study notes: This header is essential for understanding how proprietary command transport, AMDTP streaming, and hwdep response forwarding fit together.
