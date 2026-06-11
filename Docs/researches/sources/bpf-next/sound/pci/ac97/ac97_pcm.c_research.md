# Research: sources/bpf-next/sound/pci/ac97/ac97_pcm.c

Source group: `group-004234-cf3c3774cd1e`
Grouped report: `Docs/researches/groups/group-004234-cf3c3774cd1e_research.md`

## `sources/bpf-next/sound/pci/ac97/ac97_pcm.c`
Purpose: AC'97 PCM slot/rate management layer. It maps ALSA playback/capture streams onto AC-link slots, computes valid rates from codec capabilities, programs sample-rate registers, and arbitrates slot ownership across codecs on an AC'97 bus.

Important symbols/configuration: `rate_reg_tables` and `rate_cregs` are the core slot-to-rate-register maps for playback/capture and normal/double-rate modes. `snd_ac97_set_rate()` handles VRA/VRM/DRA/SPDIF cases and updates both hardware registers and `ac97->spdif_status`. `snd_ac97_pcm_assign()` builds runtime `bus->pcms` assignments with per-codec slot maps and rates. `snd_ac97_pcm_open()` locks slots and programs rates; `snd_ac97_pcm_close()` releases them. `snd_ac97_pcm_double_rate_rules()` enforces the “>48kHz implies 2 channels only” ALSA constraint.

Dependencies: uses AC'97 capability helpers/macros from `ac97_local.h`/`ac97_id.h`, ALSA PCM core, codec/bus locking (`reg_mutex`, `bus_lock`), SPDIF status definitions from `asoundef.h`, and exported symbol infrastructure.

Integration role: this is the bridge between generic ALSA PCM objects and codec register programming. Low-level PCI drivers can describe desired AC-link slot usage and delegate the allocation/rate logic here instead of hardcoding per-controller routing.

Risks: slot assignment is stateful and shared across codecs; bad locking or stale `used_slots` state would create cross-stream conflicts. Rate programming mixes cached and live register semantics. Double-rate support is intentionally narrow: only front DAC, codec 0, specific slot layouts. Some hardware exceptions are embedded in SPDIF handling (`CS_SPDIF`, `CM9739`).

Study notes: follow the lifecycle `snd_ac97_pcm_assign()` -> `snd_ac97_pcm_open()` -> `snd_ac97_set_rate()` -> `snd_ac97_pcm_close()`. The `get_pslots()` logic explains how multicodec and AMAP/rev2.2 buses expose different slot layouts.
