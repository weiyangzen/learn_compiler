# Research: sources/bpf-next/sound/firewire/isight.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/isight.c`
- Purpose: Standalone ALSA capture/mixer driver for Apple iSight audio over FireWire.
- Important symbols/configuration: Fixed-format capture-only PCM at 48 kHz, 2-channel, `S16_BE`. Uses custom payload layout `struct audio_payload` with signature `"sght"`. Mixer exposes `Mic Capture Volume` and `Mic Capture Switch` backed by device registers.
- Dependencies/integration: Uses `iso_packets_buffer`, `fw_iso_resources`, low-level `snd_fw_transaction()`, and a raw `fw_iso_context` receive engine instead of AMDTP-domain helpers. Driver update path revalidates isoch resources after bus reset.
- Risks: Dropped-sample handling is based on the device’s `sample_total`; large discontinuities abort PCM with XRUN. Streaming setup must coordinate resource allocation, register programming, and context queueing manually, so failure paths are more intricate than AMDTP-based drivers.
- Study notes: This file is architecturally distinct from the other families; it is a direct isochronous receive driver plus simple mixer controls.
