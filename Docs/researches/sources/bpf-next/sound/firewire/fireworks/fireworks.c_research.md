# Research: sources/bpf-next/sound/firewire/fireworks/fireworks.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireworks/fireworks.c`
- Purpose: Top-level driver for Echo/Loud/Gibson devices based on the Fireworks platform.
- Important symbols/configuration: Defines module parameters for ALSA card indices/IDs and response-buffer tuning (`resp_buf_size`, `resp_buf_debug`). `get_hardware_info()` populates card identity, supported rates, MIDI/PCM counts, meter topology, and firmware quirks from `snd_efw_hwinfo`.
- Dependencies/integration: Probe allocates an ALSA card under a global `devices_used` bitmap, sets up response buffering, registers the device instance with the transaction layer, fetches hardware info, initializes streaming/proc/MIDI/PCM/hwdep, then registers the card.
- Risks: Many runtime capabilities are trusted from firmware-reported hwinfo; the code validates upper bounds but otherwise adopts device-provided topology. `resp_buf_size` is clamped, but too-small values can still constrain user-visible hwdep response delivery.
- Study notes: This file is the capability-discovery hub for Fireworks; other units mainly consume the populated `struct snd_efw`.
