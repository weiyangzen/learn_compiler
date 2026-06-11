# Research: sources/bpf-next/drivers/staging/greybus/audio_module.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/audio_module.c`
- Purpose: Greybus bundle driver for audio modules; it creates management/data connections, fetches/parses topology, registers with the codec, and handles incoming jack/button/stream events.
- Important symbols: `gb_audio_probe()`, `gb_audio_disconnect()`, `gbaudio_codec_request_handler()`, `gb_audio_add_mgmt_connection()`, `gb_audio_add_data_connection()`, jack/button event helpers.
- Dependencies/integration: depends on Greybus audio protocols, `audio_topology.c`, `audio_codec.c`, and the audio manager registry. Runtime PM suspend/resume simply disables/re-enables Greybus connections.
- Risks: `gb_audio_add_data_connection()` sets every `gbaudio_data_connection::id` to `0`, so multi-cport modules are not distinctly addressable by the codec-side lookup helpers. Manager descriptor `vid`/`pid` are hardcoded placeholders `2` and `3`.
- Study notes: probe requires at least one management and one data cport. Management connection request handling is the ingress path for headset/button events from hardware.
